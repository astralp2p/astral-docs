# apphost IPC protocol

The astral node exposes an IPC surface (`mod/apphost`) that lets local
processes route outbound queries through the node and serve inbound queries
targeting an identity the process owns. This document specifies the wire
protocol.

## Transport

The host listens on one or more endpoints of the form `<proto>:<addr>`. The
defaults are:

| Endpoint                | Notes                                  |
|-------------------------|----------------------------------------|
| `tcp:127.0.0.1:8625`    | loopback TCP                           |
| `unix:~/.apphost.sock`  | unix domain socket                     |
| `memu:apphosty`         | in-process pipe, unbuffered            |
| `memb:apphostb`         | in-process pipe, buffered              |

The two `mem` endpoints are in-process pipes. They are reachable only from code
embedded in the same process as the node — a binding linked into the host
application — and not from a separate process, so a command-line client cannot
dial them.

All endpoints carry the same protocol. A guest opens a fresh connection per
session; a session is one outbound query, one service registration, or one
inbound-query attach.

## Framing

The IPC protocol uses a binary [channel](../core-definitions/channel.md) for
messages.

## Session handshake

1. Guest connects. Host sends `mod.apphost.host_info_msg{Identity, Alias}` —
   the node's identity and local alias.
2. *(optional)* Guest sends `mod.apphost.auth_token_msg{Token}`. Host replies
   with `mod.apphost.auth_success_msg{GuestID}` on success or
   `mod.apphost.error_msg{auth_failed}` on failure.

After step 1 the guest is *anonymous*; after a successful step 2 the session
is bound to `GuestID`. Anonymous guests:

- may send queries to the node only, and only the operations of the host's
  `gate.tokenless` that the list of the node's state in `gate.states` also
  names, else `error_msg{denied}`
  ([apphost, Gate](../protocols/apphost/README.md#gate));
- have the network [`Zone`](../core-definitions/zone.md) (`ZoneNetwork`) stripped from their queries, so they cannot reach other nodes;
- may not register handlers.

A query with a zero `Caller` from an anonymous guest is routed as the node's own
identity, and an operation cannot tell it from the node. The gate bounds
what an anonymous guest reaches as the node. A query with a zero `Caller` from a
guest bound to `GuestID` is routed as `GuestID`. A guest bound to `GuestID`
sends a query to the node only if the list of the node's state in
`gate.states` names its operation.

The guest may then send any of `RouteQueryMsg`, `RegisterServiceMsg`,
`AttachQueryMsg` (the last only on a fresh sub-connection answering an
`IncomingQueryMsg`), `RejectIncomingMsg`, or a further `AuthTokenMsg`. Any
other top-level message yields `error_msg{protocol_error}` and connection
close.

How many messages the guest may send depends on the outcome, not on a fixed
count:

- **The connection stays a message channel** after every refusal — an
  `error_msg` of any code, and `query_rejected_msg`. The guest may send
  another top-level message, including another `RouteQueryMsg`.
- **The connection stops being a message channel** on two successes only: an
  accepted `RouteQueryMsg`, where it becomes the raw bytestream of that query,
  and an accepted `AttachQueryMsg`, where it is handed to the inbound query.
- **A successful** `RegisterServiceMsg` **keeps the message channel open by
  design** — that connection then carries an unbounded stream of
  `RejectIncomingMsg`.

## Sending queries

```
guest → host:  mod.apphost.route_query_msg {
                 Nonce:   Nonce,
                 Caller:  Identity,         // may be zero
                 Target:  Identity,
                 Query:   String16,
                 Zone:    Zone,             // dvn / device / network / virtual
                 Filters: []String8,        // optional
               }
host  → guest: one of:
                 mod.apphost.query_accepted_msg {}
                 mod.apphost.query_rejected_msg { Code: Uint8 }
                 mod.apphost.error_msg         { Code: String8 }
```

Caller authorization:

- zero `Caller` from an anonymous guest → routed as the node, within the
  gate;
- nonzero `Caller` from an anonymous guest → `error_msg{denied}`, the node's
  identity included; the anonymous identity holds no
  [`mod.shell.sudo_action`](../protocols/shell/types/mod.shell.sudo_action.md);
- zero `Caller` from a guest bound to `GuestID` → set to `GuestID`;
- `Caller == GuestID` → allowed;
- otherwise the guest must hold `mod.shell.sudo_action` for `Caller`, else
  `error_msg{denied}`. The action passes when the guest and `Caller` are the same
  identity, and for the node when the guest is the node's manager and the query is local, so no
  other guest routes as another identity. A manager that routes as the node holds everything the
  node holds.

Error codes returned for `route_query`: `route_not_found`,
`target_not_allowed`, `canceled`, `timeout`, `internal_error`, `denied`.

Each [routing outcome](../core-definitions/query.md#routing-outcomes) reaches
the guest as one reply:

| Outcome | Reply |
|---------|-------|
| accepted | `query_accepted_msg` |
| rejected, unavailable (`7`) included | `query_rejected_msg{Code}` |
| route not found | `error_msg{route_not_found}` |
| timeout: the routing deadline passed | `error_msg{timeout}` |
| canceled: `apphost.cancel` ended the query | `error_msg{canceled}` |
| target not allowed: a node policy such as a directory filter excludes the target | `error_msg{target_not_allowed}` |
| any other routing failure | `error_msg{internal_error}` |

No error string carries unavailable: a guest reads it as
`query_rejected_msg{Code: 7}`.

On `query_accepted_msg` the connection ceases to be a message channel and
becomes the **raw bidirectional bytestream of the accepted query**. Both
endpoints write/read query bytes directly; the session ends when either side
closes the connection. One **accepted** query per connection — a guest may
issue any number of `RouteQueryMsg`s on one connection so long as each is
refused; the first acceptance consumes it.

A query in flight can be cancelled by a separate session authenticated as the
same identity, routing
[`apphost.cancel`](../protocols/apphost/ops/apphost.cancel.md)`?query_id=<Nonce>`
to the host. A query launched without a token is cancellable only under
[`mod.apphost.cancel_query_action`](../protocols/apphost/types/mod.apphost.cancel_query_action.md).

## Receiving queries

There are two ways to register as a handler for an identity. Both require an
authenticated session and the same authorization: the registered identity
must equal `GuestID`, or the guest must hold `mod.shell.sudo_action` for it. The
registered identity must also hold
[`mod.apphost.register_handler_action`](../protocols/apphost/types/mod.apphost.register_handler_action.md),
which the user and a holder of the
[hosted identity](../protocols/apphost/types/mod.apphost.hosted_identity_role.md) role pass.
The host refuses a registration that fails either check before any handler is
installed.

### A. Register-service (push notifications on the registration conn)

```
guest → host:  mod.apphost.register_service_msg { Identity }
host  → guest: ack                              (or error_msg{denied})
```

The registration connection stays open. For each inbound query targeting
[`Identity`](../core-definitions/identity.md), the host pushes:

```
host → guest: mod.apphost.incoming_query_msg {
                QueryID: Nonce,
                Caller:  Identity,
                Target:  Identity,
                Query:   String16,
              }
```

`QueryID` is a fresh nonce the host picks for this notification and sends only
on the registration connection. It is not the query's `Nonce`, which the caller
chooses.

The host stops writing an `incoming_query_msg` when the routing query's context
ends. The host then closes the registration connection, which removes the
handler, and the caller sees `route_not_found`. A guest that stops reading its
registration connection loses the registration.

Within `QueryAttachTimeout` (5 s) the guest must do one of:

- **Accept** — open a *new* IPC connection, complete the handshake (no
  `AuthTokenMsg` needed: `QueryID` is the pairing token), and send:

  ```
  guest → host: mod.apphost.attach_query_msg { QueryID }
  host  → guest: ack              (or error_msg{route_not_found} if QueryID
                                   is unknown/expired)
  ```

  After the `Ack` this connection becomes the raw bytestream of the inbound
  query, with the guest as responder.

- **Reject** — send on the *registration* conn:

  ```
  guest → host: mod.apphost.reject_incoming_msg { QueryID, Code: Uint8 }
  ```

  The caller observes `query_rejected_msg{Code}`. The host ignores a
  `reject_incoming_msg` that arrives on any other connection, as it ignores an
  unknown `QueryID`.

- **Ignore** — after the timeout the caller observes `route_not_found`.

Closing the registration connection does **not** unregister the handler.
Removal is lazy: the handler stays in the registry, keeps being selected for
matching queries, and is dropped only when a push to it fails. Two
consequences an implementation must expect:

- **The query that triggers the removal is lost.** After the failed push the
  host continues to the next matching handler; if the closed one was the only
  match, the caller observes `route_not_found`. The *second* caller after the
  close is the first to get a clean answer.
- **One failed push is not guaranteed.** A write into a locally buffered but
  remotely closed socket can succeed, in which case the host waits out
  `QueryAttachTimeout` (5 s), answers `route_not_found`, and leaves the
  handler registered. A stale registration can therefore outlive more than one
  inbound query.

For prompt, deterministic removal use the bind connection described in
section B, whose close removes every handler registered with that token.

### B. Register-handler (host dials a guest-side IPC endpoint)

The guest issues a normal `route_query` to the host with method
`apphost.register_handler`:

```
Query: "apphost.register_handler?endpoint=<proto>:<addr>&token=<Nonce>"
```

On `query_accepted_msg` the host sends [`ack`](../primitive-types/ack.md) over the resulting
bytestream and registers the handler. The host keeps the handler in its
registry; the original query conn is closed.

For each inbound query targeting `GuestID`, the host **dials `endpoint` as a
fresh IPC connection** and sends:

```
host    → handler: mod.apphost.handle_query_msg {
                     IpcToken: Nonce,         // == registered token
                     ID:       Nonce,         // query nonce
                     Caller:   Identity,
                     Target:   Identity,
                     Query:    String16,
                   }
handler → host:    one of:
                     ack                            (accept)
                     mod.apphost.query_rejected_msg { Code: Uint8 }
                     mod.apphost.error_msg          { Code: String8 }
                     (or close) ─────────────────────── route_not_found to caller
```

On `Ack` the dialed connection becomes the raw bytestream for that query.
The handler must therefore listen on `endpoint` (any `tcp` / `unix` / `memu`
/ `memb` address it owns) before registering.

Lifecycle:

- A failed dial removes the handler from the registry.
- For explicit, immediate cleanup the guest may open a session, route
  `apphost.bind`, send `mod.apphost.bind_msg{Token}` on the resulting
  bytestream, and keep that bind connection open. When the bind connection
  closes, every handler registered with that `Token` is removed.
- A failed dial also ends the guest's bind session for the handler's `Token`,
  at most once per guest in any 30 s window, so a guest that re-binds on a
  closed bind connection registers its handlers again. A failed dial before
  the guest's `bind_msg` for that `Token` ends the next session that binds the
  `Token` within 30 s. See
  [`apphost.bind`](../protocols/apphost/ops/apphost.bind.md).

## Error codes (`mod.apphost.error_msg.Code`)

| Code                 | Meaning                                            |
|----------------------|----------------------------------------------------|
| `auth_failed`        | invalid `AuthTokenMsg`                             |
| `denied`             | guest lacks the required authorization             |
| `route_not_found`    | no node on the path routes the query               |
| `target_not_allowed` | a node policy excludes the target                  |
| `canceled`           | query was cancelled                                |
| `timeout`            | the routing deadline passed                        |
| `protocol_error`     | unexpected/invalid message; connection is closed   |
| `internal_error`     | catch-all                                          |
