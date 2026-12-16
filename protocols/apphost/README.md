# apphost

The `apphost` protocol exposes on-device APIs that let local apps access the
astral network via the node — access token issuance, query handler
registration, app contract signing, contract requests, app requests, and object
holds.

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
it writes an approval, the proposal of the approver's contract to the host and
the approver's issuer signature. The approver is the node, or the user when the
answer is `as=user`, and then the contract's issuer is the user. The host signs that contract as subject and then signs the contract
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

[`apphost.raise_app_request`](ops/apphost.raise_app_request.md) files a
[`mod.apphost.signed_app_request`](types/mod.apphost.signed_app_request.md)
into SwarmState for an app the node hosts. The app asks the swarm for a yes or no
about an `Intent` for a `Subject`, and learns the answer by following
SwarmState. The host signs the request with the key it minted for the app, so
`FiledBy` is always the app. The app is not a member, so SwarmState admits the
request once it holds the app's registration contract
([`mod.apphost.app_request`](types/mod.apphost.app_request.md#admission)). The
operation gates as `apphost.request_contract` does, and caps one app at 64 open
requests.

The user, or a node that auth allows
[`mod.user.manage_swarm_action`](../user/types/mod.user.manage_swarm_action.md),
answers it with [`user.answer_request`](../user/ops/user.answer_request.md), signing as
that node or as the user: a
[`mod.user.signed_approval`](../user/types/mod.user.signed_approval.md) or a
[`mod.user.signed_decline`](../user/types/mod.user.signed_decline.md). The app
sets no approver level and cannot ask for more or fewer answerers. SwarmState
admits an answer of the user or of any member. Whether its issuer may give it is
checked when an app reads it, so an answer whose issuer later loses the power, or
is expelled, drops out of what apps see.

The app reads its outcome from the answers it may see:

| Answers the app sees | Outcome |
|----------------------|---------|
| any decline | `declined` |
| no decline, any approval | `approved` |
| neither, after the request's `Timeout` | `expired` |

Every reader that sees the same answers reaches the same outcome. A decline that
arrives later can still turn an approval the app has already seen into
`declined`. The request's status stays `open` until its `Timeout` and then
`expired`, since an answer never moves a request's status
([`mod.user.request_status`](../user/types/mod.user.request_status.md)). The app
reads the outcome from the answers, not from the status.

An app follows SwarmState itself with
[`user.follow_swarm_state`](../user/ops/user.follow_swarm_state.md) and reads an
entry with [`vfs.read`](../vfs/ops/vfs.read.md) of the path the entry's
[`mod.user.swarm_state_ref`](../user/types/mod.user.swarm_state_ref.md) names,
in the node's VFS ([user, SwarmState files](../user/README.md#swarmstate-files)).
It sees the requests whose `FiledBy` or `Subject` is the app, the answers that
name such a request whose issuer is the swarm user or passes
`mod.user.manage_swarm_action` through the auth walk, and the contracts whose
`Issuer` or `Subject` is the app, and no other entry. It lists no folder of
`/swarmstate`. A
`Subject` may be another app, which then sees the request and its answers too
([`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md)).
The follow stream gives the app the refs of those entries alone, and only `eos`
when there are none; an answer that enters before its request follows the
request. The app reads each entry by its `id`, one per call.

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
