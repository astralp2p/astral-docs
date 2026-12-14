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
| [App](../core-definitions/app.md) registration | the node that hosts the app, when an app calls `apphost.register` | the user, every node that holds [ManageSwarm](../protocols/user/types/mod.user.manage_swarm_action.md), the node's manager on its node, and the host itself while [the switch](#the-switch) is on | [`mod.apphost.approve_app_registration_action`](../protocols/apphost/types/mod.apphost.approve_app_registration_action.md) |
| Join | the carrier, when a node calls `user.join` | the user, the node's manager on its node, and a caller that may sign as the user, with the user key; the carrier itself, with its node key, when it holds ManageSwarm and adopts the node | [`mod.user.approve_join_action`](../protocols/user/types/mod.user.approve_join_action.md); for the carrier's own Membership, [`mod.user.adopt_node_action`](../protocols/user/types/mod.user.adopt_node_action.md) |

* [`user.answer_request`](../protocols/user/ops/user.answer_request.md) answers
  a request: `approve` or `decline`. It asks auth for the action of the
  request's kind on behalf of the caller, and answers `no power` when auth
  refuses. [`user.swarm_requests`](../protocols/user/ops/user.swarm_requests.md)
  lists the requests with their status. The answer is signed with the node key
  or the user key, never with the caller's own key: `-as node` or `-as user`
  chooses, and a caller that names neither gets the user key for a join, an
  expel request or an app request of level `user`, and the node key otherwise. An approval is checked against its
  signer when it is read, so the signer must hold the power too.
* A join is answered with the user key, on a node that can sign with it. The
  user and every node that holds ManageSwarm hold the approve action, a node
  not as itself through its own ManageSwarm, but only the user, the manager and
  a caller that may sign as the user choose the user key: a holder brings nodes
  in with `user.adopt` instead (below). A node with a
  Membership alone holds no power over a join. A contract the user or a holder
  signs that names the action hands the right on.
* The manager answers every request on its own node, by appointment, for a
  query that originates on the node: a join, an expel request, an app
  registration, a contract request and an app request. Its answer carries the node key or the
  user key, never its own, and it gets no power that its node and the user
  lack. It answers a join with the user key, held by the node or through a
  signer binding such as a Coldcard's. Only the user, the manager and a caller
  that may sign as the user choose the user key; a node that calls as itself
  does not
  ([`user.answer_request`, Signers](../protocols/user/ops/user.answer_request.md#signers)).
* A node that holds ManageSwarm brings a node in without the user key.
  [`user.adopt`](../protocols/user/ops/user.adopt.md) on the holder, called by
  the holder itself or its manager, makes the holder the issuer of the new
  node's Membership, which it signs with its node key; no answer is needed.
  Only the node itself, its manager and the user may call `user.adopt` on a
  node ([`mod.user.adopt_node_action`](../protocols/user/types/mod.user.adopt_node_action.md)).
  A user caller gets a Membership from the user, and so does a node or manager
  caller on a node without ManageSwarm, once the user's approval comes.
  Expelling the holder voids every Membership it issued.
* A node that holds ManageSwarm approves an app registration on its own, when
  the request reaches it, so a node that holds it itself, such as a node a
  claim made, approves its own apps at once. A host without ManageSwarm waits
  for a holder or the user. The user approves it with
  `user.answer_request` on a node that may approve, for example the node that
  holds the user key.
* An answer is information. An approval or a decline leaves the request's
  status as it is, and a decline does not end a registration or a join that
  waits: only a result or the end of the hour does. The user may still approve
  after a decline until the request's `Timeout`. A decline that the user key
  signs ends the automatic answer of every node, so no node approves that
  request on its own afterwards.
* A node caps the open requests it files, because every member keeps every
  request: a host holds at most 4 open registrations of one web origin and
  name, and 64 in all, and a carrier at most 4 open joins of one joiner and 64
  in all. A call that would pass a cap answers `registration declined` or `too
  many open join requests`.
* An approval app, such as Control Plane, lists requests with
  `user.swarm_requests` and answers them with `user.answer_request`, under a
  token that auth allows. As the node's manager it uses its own token and
  answers a join or an expel request with `-as user`.

### The switch

`register_self_approve` in `apphost.yaml` lets the host approve the
registration of an app it hosts, whether or not it holds ManageSwarm. It is off by
default.

```yaml
# apphost.yaml
register_self_approve: true
```

* On a claimed node the switch lets the host approve a request it filed itself.
  It never lets a host approve a request another host filed. The host passes it
  on to nobody: the setting belongs to this node.
* On an unclaimed node SwarmState holds no request, so the switch lets the host
  mint the app at once.
* `apphost.register` is on the `tokenless` list, so any local program, or any
  page open in a local browser, can file a registration. With the switch on, the
  host approves each of them itself, and the registrant needs no
  approver. This is why it is off by default.

### Before the claim

* A `fresh` node answers nothing but the manager appointment. The manager is
  provisioned by `sys.register_manager` itself, with no request.
* An `unclaimed` node has no user, so SwarmState admits no entry on it. A
  registration files no request there. It is declined with `registration
  declined: this node is unclaimed and register_self_approve is off`, unless the
  switch is on, and then the node mints the app. A join request cannot be
  carried to it: `user.carry_join` answers `no active contract`.
* The claim adds the contracts of the apps registered before it to
  SwarmState.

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
register_self_approve: false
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
```

* A session without a token calls `user.bootstrap` or `user.join` on a `fresh`
  node and claims it in one query. `sys.register_manager` is not on the
  `tokenless` list, so a test that appoints a manager calls it with the node's
  token.
* The `unclaimed` and `claimed` lists keep their defaults, and the switch stays
  off. A test whose node registers an app while unclaimed, or as a node without
  ManageSwarm that no holder answers, turns `register_self_approve` on for that node
  alone, in its own configuration.
* A `tokenless` list that names `user.bootstrap` and `user.join` lets any local
  program, or any page open in a local browser, claim a `fresh` node. This
  configuration does not belong on a node a user owns.
