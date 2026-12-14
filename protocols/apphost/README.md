# apphost

The `apphost` protocol exposes on-device APIs that let local apps access the
astral network via the node — access token issuance, query handler
registration, app contract signing, contract requests, and object holds.

A local app connects as an anonymous guest or authenticates with an access
token. An anonymous (or expired-token) guest is confined to the `Device` and
`Virtual` [`Zones`](../../core-definitions/zone.md) — the `Network` zone is
stripped from its queries, so it cannot reach other nodes (a query to another
node fails with `route_not_found`). Authenticating retains the `Network` zone
and binds the session, and the queries it makes, to the token's
[`Identity`](../../core-definitions/identity.md).

A guest arriving over the WebSocket endpoint carries its browser origin under
the `origin-web` key in the query's `Extra`; per-origin authorization is left
to the individual operations.

## Permits

An app holds no node-local grant. Every action an app takes, on its own node or
another, is authorized by its contract chain: a contract from its host, back through the
approver's contract to the host, to a handler or the external authority that allows the action
([user, App grants](../user/README.md#app-grants)). Every contract in the chain
carries both signatures ([auth, Authority in a
swarm](../auth/README.md#authority-in-a-swarm)). The node keeps no
grant table; a node upgraded from a release that kept one drops
`apphost__grants` at start.

`apphost.request_contract` and
[`sys.register_manager`](../sys/ops/sys.register_manager.md) check every permit
they receive before anything is filed or signed. A permit that fails the check
refuses the whole call with an `error_message` reading `invalid permit:
<action>: <detail>`, and nothing is filed or signed. The check refuses:

* a permit without an action, as `invalid permit: missing action`;
* an action the node does not know, as `invalid permit: <action>: unknown
  action`;
* an action that allows nothing unconstrained, sent without constraints, as
  `invalid permit: <action>: requires constraints`;
* a `mod.services.service_discovery_action` permit whose constraints do not
  hold exactly one `mod.services.discovery_scope`, as `invalid permit:
  mod.services.service_discovery_action: constraints must hold exactly one
  discovery scope`, or whose scope names no service, as `invalid permit:
  mod.services.service_discovery_action: discovery scope names no service`.

The check also refuses a permit that carries constraints for an action that
evaluates none, as `invalid permit: <action>: constraints the action ignores`.
Such an action would ignore the constraints when it authorizes, so the permit
would allow the action in full, wider than the request shows
([auth](../auth/README.md)).

## Contract requests

[`apphost.request_contract`](ops/apphost.request_contract.md) files a
[`mod.user.signed_contract_request`](../user/types/mod.user.signed_contract_request.md)
into SwarmState for an app the node hosts
([SwarmState entries](../user/README.md#swarmstate-entries)). A node that auth
allows approves it with [`user.answer_request`](../user/ops/user.answer_request.md):
it writes an approval, the proposal of its contract to the host and its issuer
signature. The host signs that contract as subject and then signs the contract
to the app, so the app's authority is the chain app, host, approver, and on
through the approver's issuers to the handler or the external authority that
allows the action ([user, App grants](../user/README.md#app-grants)). The host
never signs for a request another node filed.

A registration asks for no permits. [`apphost.register`](ops/apphost.register.md)
issues the identity and the access token once a registration request is
approved, and the app asks for other permits with `apphost.request_contract`.
`register_self_approve` in `apphost.yaml` lets the host approve its own apps'
registrations; it is off by default ([Node Policies](../../topics/node-policies.md#the-switch)).

## App requests

An app asks the swarm for a yes or no about something only it understands with
[`apphost.request_approval`](ops/apphost.request_approval.md). The app is no
swarm member and signs no entry, so its host files the request in SwarmState as
a [`mod.apphost.signed_custom_request`](types/mod.apphost.signed_custom_request.md)
([SwarmState entries](../user/README.md#swarmstate-entries)). The request
carries an opaque payload of at most 1 KiB, which only the app reads, an
optional line of at most 120 characters for the approver, and the app's
[level](types/mod.apphost.approver_level.md): `user` for the user alone, or
`manage_swarm` for the user or a node that holds
[ManageSwarm](../user/types/mod.user.manage_swarm_action.md). A host keeps at
most 4 open app requests for one app and 16 for the node.

An approver answers on any member node with
[`user.answer_request`](../user/ops/user.answer_request.md), as
[`mod.apphost.approve_custom_request_action`](types/mod.apphost.approve_custom_request_action.md)
allows: with the user key for a request of level `user`, and with the user key
or a holder's node key for a request of level `manage_swarm`. The answer reaches
the host by the pull of SwarmState. The host, and only the host, then closes the
request with a
[`mod.apphost.signed_custom_request_result`](types/mod.apphost.signed_custom_request_result.md)
that names the first answer it may act on, an approval or a decline, and tells
the app the outcome: `approved`, `declined` or, when the request's `Timeout`
passes first, `expired`. A decline the host acts on ends the request, unlike a
decline of any other request.

```text
App                             Host          SwarmState              Approver's node
 |-- apphost.request_approval -->|                |                         |
 |   level, line, payload        |-- the request->|-- pulled -------------->|
 |<-- the request's entry ID ----|                |                         |
 |                               |                |<- user.answer_request --|
 |                               |<-- pulled -----|   approval or decline   |
 |<-- the answer ----------------|                |                         |
 |                               | checks the     |                         |
 |                               | issuer's power |                         |
 |                               |-- the result ->|                         |
 |<-- the result ----------------|                |                         |
 |-- ack ----------------------->| delivered      |                         |
```

The host sends the outcome on the open stream of `apphost.request_approval`.
When that stream is gone, it calls the app back with
[`apphost.request_answered`](ops/apphost.request_answered.md) until the app acks,
for up to 24 hours after the request's `Timeout`. An app re-attaches to its
request at any time with
[`apphost.request_outcome`](ops/apphost.request_outcome.md). The host counts an
outcome delivered only on the app's `ack`, keeps that record in its own
database, never in SwarmState, and picks up every outcome it has not delivered
after a restart. Delivery is at least once, so the app counts each outcome once
by the request's entry ID.

## Node states and the manager

The node's state (`fresh`, `unclaimed` or `claimed`) and its manager belong to
the [`sys`](../sys/README.md) protocol: [Node states](../sys/README.md#node-states)
and [Manager](../sys/README.md#manager). The gate reads the state from `sys`.

## Gate

apphost passes every query of an IPC, WebSocket or HTTP session through the
gate before routing it. A query to the node is a query whose target is zero or
the node's identity. The gate applies these rules:

* A session without a token sends queries to the node only, and only the
  operations `gate.tokenless` lists.
* Every query to the node, with a token or without, names an operation that the
  list of the node's state in `gate.states` holds.
* A query with a token to another identity passes the gate.
* An entry is an operation path, or `*`. The entry `*` matches every
  operation. No other entry is a pattern: `user.*` matches no operation.

The gate refuses an IPC or WebSocket query with `error_msg{denied}` and an HTTP
query with status `403`. The node's token obeys the state lists as every other
token does. A query the gate admits is then authorized by its operation.

A query from a session without a token carries a zero caller, and the node
routes a zero caller as its own identity. An operation cannot tell such a query
from the node's own. apphost routes a query with a zero caller from a session
with a token as the session's identity.

| List | Default operations |
|------|--------------------|
| `tokenless` | `.spec`, `apphost.register`, `sys.register_manager`, `user.info` |
| `states.fresh` | `.spec`, `sys.register_manager`, `user.info` |
| `states.unclaimed` | `.spec`, `user.info`, `user.derive_identity`, `user.bootstrap`, `user.join`, `apphost.register`, `apphost.bind`, `apphost.register_handler`, `apphost.cancel`, `nodes.resolve_endpoints`, `crypto.register_signer` |
| `states.claimed` | `*` |

Under the default lists, a session without a token reaches `.spec`,
`sys.register_manager` and `user.info` on a `fresh` node, `.spec`,
`user.info` and `apphost.register` on an `unclaimed` node, and the four
`tokenless` operations on a `claimed` node. `.spec` lists the node's
operations and changes nothing, so a client discovers what it may call before
it holds a token. A node whose `apphost.yaml` supplies its own lists adds
`.spec` to them itself.

The `unclaimed` list holds [`apphost.bind`](ops/apphost.bind.md),
[`apphost.register_handler`](ops/apphost.register_handler.md) and
[`apphost.cancel`](ops/apphost.cancel.md), so an app with a token serves before the
claim. The `tokenless` list holds none of the three.

The `unclaimed` list holds
[`nodes.resolve_endpoints`](../nodes/ops/nodes.resolve_endpoints.md), so the
manager reads the node's endpoints before the claim, and another device claims
the node by address. The operation requires
[`mod.nodes.connect_action`](../nodes/types/mod.nodes.connect_action.md)
itself. The `tokenless` list does not hold it.

The `unclaimed` list holds
[`crypto.register_signer`](../crypto/ops/crypto.register_signer.md), so the
manager binds a signer for the user key, such as a Coldcard's, before the
claim. The operation admits the manager alone while the node is unclaimed. The
`tokenless` list does not hold it.

* A WebSocket session is gated as an IPC session is, whatever its `Origin`
  header. Any page open in a local browser reaches what the gate admits a
  session without a token.
* A key `apphost.yaml` supplies replaces that list. An omitted key keeps its
  default.

The default configuration:

```yaml
gate:
  tokenless: [.spec, apphost.register, sys.register_manager, user.info]
  states:
    fresh: [.spec, sys.register_manager, user.info]
    unclaimed: [.spec, user.info, user.derive_identity, user.bootstrap, user.join, apphost.register,
                apphost.bind, apphost.register_handler, apphost.cancel, nodes.resolve_endpoints,
                crypto.register_signer]
    claimed: ["*"]
```
