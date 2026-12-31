# apphost

The `apphost` protocol exposes on-device APIs that let local apps access the
astral network via the node — access token issuance, query handler
registration, app contract signing, contract requests, app requests, app groups,
and object holds.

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

## Clauses

An app holds no node-local grant. The node keeps no grant table; a node upgraded from a
release that kept one drops `apphost__grants` at start. An app holds what its contracts give it:

* its hosting contract, which its host issues when it mints the app and which carries
  [`mod.apphost.hosted_identity_role`](types/mod.apphost.hosted_identity_role.md) and no other
  clause. The role backs the actions an app takes as itself: registering a handler, advertising
  a service, reading and registering blueprints, and registering describers, finders, searchers
  and indexers;
* the actions it asks for with
  [`apphost.request_contract`](ops/apphost.request_contract.md): a contract from its host, back
  through the approver's contract to the host, to a [chain root](../auth/README.md#chain-roots)
  that allows the action ([user, App grants](../user/README.md#app-grants)). Every contract in the
  chain carries both signatures ([auth, Authority](../auth/README.md#authority)).

A clause names a role or an action, and nothing else
([auth, Kinds of type](../auth/README.md#kinds-of-type)). A role clause has `Delegation` 0. No
contract request asks for a role: the host issues the hosted roles, and an app asks to be a member
of an app group with [`apphost.join_group`](ops/apphost.join_group.md) ([App groups](#app-groups)). Any registered action
type may be a clause, but a clause grants only when the approver roots it: the user and a swarm
manager approve reads of objects and of any VFS, through the swarm trusted member role. The user
alone approves `mod.vfs.write_action`, on the VFSes the clause names. No one
approves `mod.crypto.register_signer_action` or
`mod.services.discover_service_action` for an app, and the node's own rows root nothing for it.
A VFS owner lends a read or a write of its own VFSes only in a contract it signs itself
([`auth.sign_contract`](../auth/ops/auth.sign_contract.md)), not through an app's request.

`apphost.request_contract` and
[`sys.register_manager`](../sys/ops/sys.register_manager.md) check every clause they receive
before anything is filed or signed. A clause that fails the check refuses the whole call with an
`error_message`, and nothing is filed or signed. The check refuses:

* a clause without a type, as `invalid clause: missing type`;
* a type the node does not know, as `invalid clause: <type>: unknown type`;
* an action that allows nothing unconstrained, sent without constraints, as
  `invalid clause: <type>: requires constraints`;
* a `mod.services.discover_service_action` clause whose constraints do not hold exactly one
  [`mod.services.discovery_scope`](../services/types/mod.services.discovery_scope.md), or whose
  scope names no service, as `invalid clause: mod.services.discover_service_action: <detail>`;
* an action that carries constraints it does not evaluate, `mod.crypto.register_signer_action`
  among them, as `invalid clause: <type>: takes no constraints`;
* a bare `mod.auth.role_check`, as `invalid clause: <type>: a bare role check is not a role`;
* a role, as `invalid clause: <type>: a role is not requestable`.

The check does not ask whether the clause can be approved. An action that no approver roots is
filed, and nobody approves it ([user, `user.answer_request`](../user/ops/user.answer_request.md)).

## What the operations ask

Each operation asks a role or an action before it acts, or asks nothing and says why on its
page.

| Operation | Asks | Passed by |
|-----------|------|-----------|
| [`apphost.register_handler`](ops/apphost.register_handler.md) | [`mod.apphost.register_handler_action`](types/mod.apphost.register_handler_action.md) | the user; a holder of the hosted identity role |
| [`apphost.bind`](ops/apphost.bind.md) | [`mod.apphost.manage_handler_action`](types/mod.apphost.manage_handler_action.md), to remove the handlers of other identities | the user, the node, the manager for a local query |
| [`apphost.cancel`](ops/apphost.cancel.md) | [`mod.apphost.cancel_query_action`](types/mod.apphost.cancel_query_action.md), to cancel the query of another identity | the user, the node, the manager for a local query |
| [`apphost.create_token`](ops/apphost.create_token.md), [`apphost.list_tokens`](ops/apphost.list_tokens.md), [`apphost.delete_token`](ops/apphost.delete_token.md) | [`mod.apphost.manage_token_action`](types/mod.apphost.manage_token_action.md) | the user, the node, the manager for a local query |
| [`apphost.hold_object`](ops/apphost.hold_object.md) | [`mod.apphost.hold_object_action`](types/mod.apphost.hold_object_action.md) | the user, the node; no app |
| [`apphost.request_contract`](ops/apphost.request_contract.md), [`apphost.raise_app_request`](ops/apphost.raise_app_request.md) | [`mod.apphost.hosted_identity_role`](types/mod.apphost.hosted_identity_role.md) | the node, a swarm member, an identity its host issued a hosting contract |
| [`apphost.create_group`](ops/apphost.create_group.md), [`apphost.list_group`](ops/apphost.list_group.md), [`apphost.join_group`](ops/apphost.join_group.md) | [`mod.apphost.hosted_identity_role`](types/mod.apphost.hosted_identity_role.md); the last two also ask [`mod.apphost.app_group_member_role`](types/mod.apphost.app_group_member_role.md), to tell who is a member | the node, a swarm member, an identity its host issued a hosting contract |
| [`apphost.hosts`](ops/apphost.hosts.md) | [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md) | the user, the node, a swarm member |
| [`apphost.register`](ops/apphost.register.md) | nothing of the caller; the approval asks [`mod.apphost.approve_app_registration_action`](types/mod.apphost.approve_app_registration_action.md) of the signer | the user, a holder of the swarm manager role, the node while `register_auto_approve` is on |
| [`apphost.unhold_object`](ops/apphost.unhold_object.md), [`apphost.list_held_objects`](ops/apphost.list_held_objects.md), [`apphost.whoami`](ops/apphost.whoami.md) | nothing: each reads or deletes the caller's own rows | |

## Contract requests

[`apphost.request_contract`](ops/apphost.request_contract.md) files a
[`mod.user.signed_contract_request`](../user/types/mod.user.signed_contract_request.md)
into SwarmState for an app the node hosts
([SwarmState entries](../user/README.md#swarmstate-entries)). The approver answers it with
[`user.answer_request`](../user/ops/user.answer_request.md), and the operation writes an approval, the proposal of the approver's contract to the host and
the approver's issuer signature. The approver is the node, or the user when the
answer is `as=user`, and then the contract's issuer is the user. The host signs that contract as subject and then signs the contract
to the app, so the app's authority is the chain app, host, approver, and on
through the approver's issuers to the chain root that
allows the action ([user, App grants](../user/README.md#app-grants)). The host
never signs for a request another node filed.

A registration asks for no clauses. [`apphost.register`](ops/apphost.register.md)
issues the identity and the access token once a registration request is
approved, and the app asks for actions with `apphost.request_contract`.
`register_auto_approve` in `apphost.yaml` lets the host approve its own apps'
registrations with no `user.answer_request`; it is off by default ([Node Policies](../../topics/node-policies.md#the-switch)).
No node approves the registration of another host on its own. Every other
approval is a `user.answer_request` by the user or by a holder of the
[swarm manager](../user/types/mod.user.swarm_manager_role.md) role.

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

The user, or a node that holds the
[swarm manager](../user/types/mod.user.swarm_manager_role.md) role,
answers it with [`user.answer_request`](../user/ops/user.answer_request.md), signing as
that node or as the user: a
[`mod.user.signed_approval`](../user/types/mod.user.signed_approval.md) or a
[`mod.user.signed_decline`](../user/types/mod.user.signed_decline.md). The app
sets no approver level and cannot ask for more or fewer answerers. SwarmState
admits an answer of the user or of any member once it holds the request. Whether
its issuer may give it is checked when an app reads it, so an answer whose issuer later loses the power, or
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
[`user.follow_swarmstate`](../user/ops/user.follow_swarmstate.md) and reads an
entry with [`user.get_swarm_entry`](../user/ops/user.get_swarm_entry.md)
and the entry's `id`.
It sees the app requests whose `FiledBy` or `Subject` is the app, its own requests to join an app group, the answers that
name such a request whose issuer is the swarm user or holds the swarm manager role, and the contracts whose
`Issuer` or `Subject` is the app, and no other entry. A
`Subject` may be another app, which then sees the request and its answers too
([`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md)).
The follow stream gives the app the refs of those entries alone, and only `eos`
when there are none. An answer enters SwarmState after its request, so its ref
follows the request's. The app reads each entry by its `id`, one per call.

## App groups

An app group is a named group of apps in a swarm, such as the apps that keep one wiki together. It has
a `Name` for people, unique in the swarm, and a `Purpose` that apps look for. Groups may share a
purpose.

```text
 app A              node 1                SwarmState              node 2              app B
   │  create_group    │                       │                      │   list_group     │
   ├─────────────────►│  signed_app_group     │                      │◄─────────────────┤
   │                  ├──────────────────────►│ ───── sync ─────────►│                  │
   │                  │                       │                      │   join_group     │
   │                  │                       │  join request        │◄─────────────────┤
   │                  │                       │◄─────────────────────┤                  │
   │       the user or a swarm manager: user.answer_request          │                  │
   │                  │                       │  signature as app B  │                  │
   │                  │                       │◄─────────────────────┤                  │
   │                  │                       │  signed_contract     │                  │
   │                  │                       ├─────────────────────►├─────────────────►│
```

* **Create.** Any app the node hosts creates a group with
  [`apphost.create_group`](ops/apphost.create_group.md). Nobody approves it. The host signs the
  [`mod.apphost.signed_app_group`](types/mod.apphost.signed_app_group.md), whose entry ID is the ID of
  the group. The creator is the first member.
* **Find.** [`apphost.list_group`](ops/apphost.list_group.md) streams the groups by name, by purpose or
  by the caller's membership, each with its members.
* **Join.** [`apphost.join_group`](ops/apphost.join_group.md) files a
  [`mod.apphost.signed_app_group_join_request`](types/mod.apphost.signed_app_group_join_request.md). The
  user or a swarm manager approves it with
  [`user.answer_request`](../user/ops/user.answer_request.md): the approver signs a contract straight to
  the app that carries [`mod.apphost.app_group_member_role`](types/mod.apphost.app_group_member_role.md)
  for that group alone, and the app's host signs it with the app's key. The host signs only for a
  request its app filed, only the clause of the group that request names, only from an issuer that
  may approve it, and only when an expelled party did not propose it.

Two nodes that have not synced may create groups with one name, and SwarmState keeps both. Every node
then gives them the same names: the groups are read by `CreatedAt`, then by ID, the first one keeps the
name, and each later one gets the first free number, such as `Home wiki 2`.

**A name is no proof of which group it is; the ID is.** The host states `CreatedAt`, and no node checks it.
An older group that arrives later takes the plain name, and a member of the swarm can state an early
time to take the name of a group on purpose. A contract names a group by its ID, so no member changes
group, but an app that joins by name then asks for the other one. An app keeps the ID of the group it
chose, and an approver goes by the ID, the creator and the host.

Membership tells apps who belongs together and grants no action. What the members share is up to the
apps.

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
[`nodes.resolve_endpoints`](../nodes/ops/nodes.resolve_endpoints.md), so a caller that passes
[`mod.nodes.resolve_endpoints_action`](../nodes/types/mod.nodes.resolve_endpoints_action.md) reads
the node's endpoints before the claim. The operation asks the action itself, and only the user,
the node and a swarm member pass it: the node's manager holds none of the three, so it is
answered `not permitted`. The `tokenless` list does not hold the operation.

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
