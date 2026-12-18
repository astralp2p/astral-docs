# apphost.cancel

Cancel an en-route query by nonce.

A query records the guest session that launched it. That session cancels it,
and no other does. The record names the session's authenticated
[`Identity`](../../../core-definitions/identity.md), not its connection, so a
second connection authenticating with the same token cancels the query too. A
caller-supplied identity establishes no ownership.

A query launched by a token-less session records no owner. No session owns
such a query, so only the administrative path below cancels it.

The record lives only while the query is en route. The host writes it before
routing the query and removes it once routing returns.

A nonce already en route keeps its first owner. A second query choosing that
nonce does not take the record over, and is uncancellable.

## Authorization

Asks [`mod.apphost.cancel_query_action`](../types/mod.apphost.cancel_query_action.md)`{QueryID}` for the session's authenticated identity, before it cancels a query owned by another session or by none. Cancelling the session's own query asks nothing. If no row passes, it returns `error_message` `query not found`, the answer to a query that is not en route, so a caller learns nothing about the nonces other apps hold. A token-less session carries no identity of its own, so it never passes. Local-only — a query from the network is answered `origin not allowed: network`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| apphost | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* query_id (nonce64, required) – Nonce of the query to cancel.
* cause (string) – Optional cause attached to the cancellation as an error.

## Returned objects

The operation returns one of:
* An `error_message` object if the query is not en route, or the caller may not
  cancel it. The two cases are indistinguishable.
* An `ack` object if the query was cancelled.

## Examples

```shellsession
$ astral-query apphost.cancel -query_id a3f1c2d4e5b6f708 -cause "user aborted" -out text
#[ack]
```
