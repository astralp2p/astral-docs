# Node Policies

A node decides what it lets in at two levels. The gate decides which
operations are open at all, by whether the caller has a token and what state
the node is in. Authorization decides the questions that need an answer each
time: may this app register, may this node join the swarm. Each of those
questions is a request in SwarmState, and the user, or a node that auth allows,
answers it. The node asks no delegate and holds no admission setting of its own,
except one switch for the host's approval of its own apps
([The switch](#the-switch)). [Node Setup](node-setup.md) explains the node
states and the manager this page relies on.

## The gate

apphost passes every query of an IPC, WebSocket or HTTP session through the
gate before routing it ([apphost, Gate](../protocols/apphost/README.md#gate)).
`gate` in `apphost.yaml` holds two kinds of list:

* `gate.tokenless` – the operations a session without a token may call. Such a
  session reaches the node only, never an app: a query without a token runs
  with the node's own authority, and an app must never receive a query nobody
  authenticated.
* `gate.states.fresh`, `gate.states.unclaimed`, `gate.states.claimed` – the
  operations any query to the node may call in that state, with a token or
  without.

A session without a token needs the operation on both lists. A query with a
token to another identity, such as an app, passes the gate. An entry is an
operation path, or `*`, which matches every operation; no other entry is a
pattern. The gate refuses an IPC or WebSocket query with `error_msg{denied}`
and an HTTP query with status `403`. An operation the gate admits still checks
the caller's authorization itself.

What a session reaches under the default lists:

| State | Without a token | With a token, the node's token included |
|-------|-----------------|-----------------------------------------|
| `fresh` | `.spec`, [`sys.register_manager`](../protocols/sys/ops/sys.register_manager.md), [`user.info`](../protocols/user/ops/user.info.md) | the same |
| `unclaimed` | `.spec`, `user.info`, [`apphost.register`](../protocols/apphost/ops/apphost.register.md) | `.spec`, `user.info`, [`user.derive_identity`](../protocols/user/ops/user.derive_identity.md), [`user.bootstrap`](../protocols/user/ops/user.bootstrap.md), [`user.join`](../protocols/user/ops/user.join.md), `apphost.register`, [`apphost.bind`](../protocols/apphost/ops/apphost.bind.md), [`apphost.register_handler`](../protocols/apphost/ops/apphost.register_handler.md), [`apphost.cancel`](../protocols/apphost/ops/apphost.cancel.md), [`nodes.resolve_endpoints`](../protocols/nodes/ops/nodes.resolve_endpoints.md), [`crypto.register_signer`](../protocols/crypto/ops/crypto.register_signer.md) |
| `claimed` | `.spec`, `apphost.register`, `sys.register_manager`, `user.info` | every operation |

A list the file supplies replaces the default list, and an omitted list keeps
its default. `apphost.yaml` and `user.yaml` accept no key a module does not
know: a node whose file names one does not start.

The gate admits an operation and no more. `user.bootstrap` and `user.join`
admit the node and the manager alone, `crypto.register_signer` admits the
manager alone while the node is unclaimed, and `nodes.resolve_endpoints`
checks the caller's authorization itself.

## Answering requests

A request is a signed entry that a node files in SwarmState, and it stays
answerable for at most 1 hour. Two kinds come from the operations this page
treats:

| Request | Filed by | Answered by | Action |
|---------|----------|-------------|--------|
| [App](../core-definitions/app.md) registration | the node that hosts the app, when an app calls `apphost.register` | the user, every node that holds the swarm manager role, and the host itself while [the switch](#the-switch) is on | [`mod.apphost.approve_app_registration_action`](../protocols/apphost/types/mod.apphost.approve_app_registration_action.md) |
| Join | the carrier, when a node calls `user.join` | the user, and the carrier when it holds the swarm manager role and issued the proposal | [`mod.user.adopt_node_action`](../protocols/user/types/mod.user.adopt_node_action.md) |

* [`user.answer_request`](../protocols/user/ops/user.answer_request.md) answers
  a request: `approve` or `decline`, signed with the key that `as` names, `node`
  (the default) or `user`. Only this node, the user and the manager may call it,
  on a query that originates on this node; any other caller is answered `not
  permitted`. It asks auth for the action of the request's kind on behalf of the
  signer, not the caller, and answers `no power` when auth refuses.
  [`user.swarm_requests`](../protocols/user/ops/user.swarm_requests.md)
  lists the requests with their status. An approval is checked against its
  issuer when it is read, and the issuer is the signer.
* The user answers a join it issued with the user key, on a node that can sign
  with it: `as=user`. A carrier that holds the swarm manager role answers a join it issued,
  one that asks for no power or for `manage_user_data` alone, with its own key:
  `as=node`. `as=node` on a node without the swarm manager role is answered `no power`. The
  manager and any other identity hold no power over a join, and the manager
  holds none over a registration either: a role grants no answer. The
  manager may call the operation, and its answer is the signer's: `as=user`, or
  `as=node` on a node that holds the role. The approve
  actions have no chain root, so a contract hands the right on only from an identity that the
  [external authority](../protocols/auth/README.md#external-authority) allows it.
* Only the host approves an app registration on its own, with no
  `user.answer_request`: a request it filed, while [the switch](#the-switch) is
  on. No other node approves a registration on its own, whatever role it holds.
  A node that holds the swarm manager role approves one with
  `user.answer_request`, `as=node`. The user approves it with
  `user.answer_request` on a node that may approve, for example the node that
  holds the user key. With the switch off, a registration waits for one of
  these answers, also on a host that holds the role itself, such as a node a
  claim made.
* An answer is information. An approval or a decline leaves the request's
  status as it is, and a decline does not end a registration or a join that
  waits: only a result or the end of the hour does. The user may still approve
  after a decline until the request's `Timeout`.
* A node caps the open requests it files, because every member keeps every
  request: a host holds at most 4 open registrations of one web origin and
  name, and 64 in all, and a carrier at most 4 open joins of one joiner and 64
  in all. A call that would pass a cap answers `registration declined` or `too
  many open join requests`.
* An approval app, such as Control Plane, lists requests with
  `user.swarm_requests` and answers them with `user.answer_request`, under a
  token that auth allows.

### The switch

`register_auto_approve` in `apphost.yaml` lets the host approve the
registration of an app it hosts, whatever its own powers are. It is off by
default.

```yaml
# apphost.yaml
register_auto_approve: true
```

* On a claimed node the switch lets the host approve a request it filed itself,
  on its own, with no `user.answer_request`. It never lets a host approve a
  request another host filed. The host passes it on to nobody: the setting
  belongs to this node. With the switch off, the host's registrations wait for
  `user.answer_request` by the user or by a holder of the swarm manager role,
  the host included when it holds the role.
* On an unclaimed node SwarmState holds no request, so the switch lets the host
  mint the app at once.
* `apphost.register` is on the `tokenless` list, so any local program, or any
  page open in a local browser, can file a registration. With the switch on, the
  host approves each of them itself, and the registrant needs no
  approver. This is why it is off by default.

### The contract switch

`contract_auto_approve` in `apphost.yaml` lets a node approve contract requests
with no `user.answer_request`. It is off by default.

```yaml
# apphost.yaml
contract_auto_approve: true
```

* The request is filed in SwarmState as with the switch off. A node with the switch
  on answers it once the request reaches that node.
* The node answers the requests of every member, its own included. It signs as
  itself when it may approve the request. Otherwise it signs as the user, when it
  stores the user's key. It never asks a signer such as a hardware device.
* The switch gives no power. A request that neither the node nor the user may
  approve waits.
* A decline that the node or the user signed ends the automatic answer.
* The setting belongs to this node, and other nodes do not follow it.
* With the switch on, an app of any member gets every clause that the node or the
  user may approve, and no person sees the request. The switch is for tests. A node
  that holds real data keeps it off.

### Before the claim

* A `fresh` node answers nothing but the manager appointment. The manager is
  provisioned by `sys.register_manager` itself, with no request.
* An `unclaimed` node has no user, so SwarmState admits no entry on it. A
  registration files no request there. It is declined with `registration
  declined: this node is unclaimed and register_auto_approve is off`, unless the
  switch is on, and then the node mints the app. A join request cannot be
  carried to it: `user.carry_join` answers `no active contract`.
* The contracts of the apps registered before the claim stay out of
  SwarmState after it, so the siblings never learn those apps. An app
  registered after the claim reaches them.

## Distribution and test configuration

The defaults are the distribution configuration. A node needs no
`apphost.yaml` or `user.yaml` for it:

```yaml
# apphost.yaml
gate:
  tokenless: [.spec, apphost.register, sys.register_manager, user.info]
  states:
    fresh: [.spec, sys.register_manager, user.info]
    unclaimed: [.spec, user.info, user.derive_identity, user.bootstrap, user.join, apphost.register,
                apphost.bind, apphost.register_handler, apphost.cancel, nodes.resolve_endpoints,
                crypto.register_signer]
    claimed: ["*"]
register_auto_approve: false
contract_auto_approve: false
```

`user.yaml` has no key.

The only way forward from `fresh` is the manager appointment. The claim
operations need a token, which the manager holds after its appointment.

A test node claims without a manager. The astrald end-to-end tests run every
node with this configuration:

```yaml
# apphost.yaml
gate:
  tokenless: [.spec, apphost.register, user.info, user.derive_identity, user.bootstrap, user.join]
  states:
    fresh: ["*"]
register_auto_approve: true
```

* A session without a token calls `user.bootstrap` or `user.join` on a `fresh`
  node and claims it in one query. `sys.register_manager` is not on the
  `tokenless` list, so a test that appoints a manager calls it with the node's
  token.
* The `unclaimed` and `claimed` lists keep their defaults.
* The switch is on, so every node approves the registrations it files, before
  the claim and after it, and a test that needs an app waits for no answer. A
  test whose subject is the approval turns the switch off, in its own
  configuration, for a node no other test uses.
* A `tokenless` list that names `user.bootstrap` and `user.join` lets any local
  program, or any page open in a local browser, claim a `fresh` node. This
  configuration does not belong on a node a user owns.
