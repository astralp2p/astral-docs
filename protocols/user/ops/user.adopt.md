# user.adopt

Bring `node`, a node without an active contract, into the swarm of this node's user, through this node as its carrier. The caller must hold [`mod.user.adopt_node_action`](../types/mod.user.adopt_node_action.md) over `node`. Its handler is node-local and allows three callers: this node itself, its [manager](../../sys/README.md#manager) and the user. No contract passes the action on, and neither a Membership nor a management contract carries it. This node asks `node`, as itself, to run [`user.join`](user.join.md) through this node, and carries the join with [`user.carry_join`](user.carry_join.md). The reply is the membership, which `node` holds as its active contract.

The adoption is a join that the carrier starts. It adds no entry type to SwarmState: `node` signs the proposal of its membership as subject, and the membership's issuer signs it too ([Joins](../README.md#joins)). The caller decides who the issuer is:

* The user: the user issues the membership. The user key signs it, in this call when this node can sign with it, and otherwise when the request is approved with [`user.answer_request`](user.answer_request.md).
* This node or its manager, on a node that holds [ManageSwarm](../types/mod.user.manage_swarm_action.md): this node issues the membership and signs it with its node key. No user key signs, and no approval is needed. The membership expires no later than this node's own Membership and its ManageSwarm contract, so it never outlives the power that issued it.
* This node or its manager, on a node that does not hold ManageSwarm: the user issues the membership, and the request waits for its approval with `user.answer_request`, as for a user caller on a node without the user key.

A membership that this node issues counts while this node holds a Membership and ManageSwarm that count, and stops counting when the user expels this node or a node in its chain ([Memberships](../README.md#memberships)).

On the node-key path this node records in memory that it adopts `node`, from the start of the call until the call returns. Only that record makes [`user.carry_join`](user.carry_join.md) propose this node as the issuer of the membership: a join that `node` starts itself, or that another member carries, gets a membership from the user. A restart drops the record, and the caller calls `user.adopt` again.

The operation runs in these steps:

1. This node resolves `node` and looks for a route to it, as [`user.join`](user.join.md) does for its carrier: a link to `node`, or an endpoint this node resolves for it, is a route, and otherwise this node broadcasts a [`mod.nearby.scan_message`](../../nearby/types/mod.nearby.scan_message.md) and waits up to 3 seconds, or to the query's deadline when that comes first. A route that this node does not find comes from [`nodes.add_endpoint`](../../nodes/ops/nodes.add_endpoint.md) or [`nodes.new_link`](../../nodes/ops/nodes.new_link.md) on this node.
2. This node sends `node` a `user.join` query as itself, with this node as the carrier. `node` admits it as an invitation ([user.join, Invitation](user.join.md#invitation)) when it arrives over a link from the carrier it names, while `node` holds no active contract and its nearby mode is not Silent.
3. The join runs as `user.join` describes it. `node` calls [`user.carry_join`](user.carry_join.md) on this node, which files the join request for `node` and a proposal of its membership, and `node` signs the proposal. Before it signs, `node` reads this node's chain and membership, takes the swarm's user from the root of that chain, and refuses the join with `identity expelled from swarm` when it holds an expulsion of itself by that user. The request and the proposal are filed by then and stay in SwarmState.
4. The membership's issuer signs it:
   * On the node-key path this node signs the contract of the proposal with its node key, as its issuer, as soon as `node` has signed. It signs only while it holds ManageSwarm, and only a contract that expires no later than its own Membership and ManageSwarm contract.
   * Otherwise the user approves the request with [`user.answer_request`](user.answer_request.md). When the caller is the user and this node can sign with the user key, this node answers the request itself as soon as `node` has signed, and the call is the user's approval. A key that a signer holds, such as a Coldcard's, signs after the user presses the device. In any other case the request stays open until it is approved with the user key, on a node that can sign with it, by the user, the manager or a caller that may sign as the user ([`user.answer_request`, Signers](user.answer_request.md#signers)).
5. With both signatures in SwarmState, this node hands `node` its membership. `node` adds this node's chain to its own SwarmState, stores the swarm's user, claims itself with the membership and answers it to this node, which returns it.

The operation ends in these cases:

* The issuer's signature completes the membership: this node returns it.
* The request's `Timeout`, 1 hour after its `FiledAt`, passes before then: the operation answers `request expired`.
* The caller disconnects: the operation stops and keeps no state. The request stays in SwarmState, and on the user's path the user may still answer it until its `Timeout`. The next `user.adopt` of `node` re-attaches to the same request.
* `node` refuses the invitation, or its join ends with an error.

A decline of the request does not end the operation: the user may still approve the request until its `Timeout`.

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`. A swarm member that relays the query as the user could otherwise add any node to the swarm.

Right after a start the operation waits until this node has loaded SwarmState before it checks the query. The operation refuses the query in these cases, in this order:

* The origin is `network`: answered `origin not allowed: network`.
* This node has no active contract: answered `no active contract`.
* `node` does not resolve: answered `unknown identity`.
* `node` resolves to the anonymous identity: answered `zero identity`.
* `node` names this node: answered `cannot join self`.
* The caller does not hold `mod.user.adopt_node_action`, because it is neither this node, its manager nor the user: answered `not permitted`. `node` is resolved before the caller is authorized.
* This node holds a ban of `node`, because the user has expelled it: answered `identity expelled from swarm`.
* SwarmState holds a membership of `node` that is in force: answered `node is already a swarm member`.

`node` can still refuse the invitation: it answers `node already claimed` when it holds an active contract, whoever the user is, and `not permitted` when its nearby mode is Silent. A node that holds an expulsion of itself by the user whose swarm it is asked to join admits the invitation and refuses the join in step 3 with `identity expelled from swarm`, after this node has filed the request and the proposal. A refusal reaches the caller as the error `node` answers to `user.join`.

## Gate

The default gate admits `user.adopt` on a `claimed` node from a session with a token: the `claimed` list of `gate.states` lists `*`. The gate refuses it on a `fresh` or `unclaimed` node and from a session without a token ([Gate](../../apphost/README.md#gate)). An `apphost.yaml` that replaces the `claimed` list of `gate.states` lists `user.adopt` for the op to run.

`gate.tokenless` does not list `user.adopt`, so a session without a token never reaches it.

## Sequence

The adoption is the join of [user, Joins](../README.md#joins) started from the other end. This node, the adopter, asks `node` to run [`user.join`](user.join.md) through it, and `node` then calls [`user.carry_join`](user.carry_join.md) on this node. The numbers name the steps of the join diagram there, and dotted arrows are the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)). After step (2) the call takes one of three branches, [A], [B] or [C], and each ends in step (4).

```text
Caller           Adopter                Joiner               User key holder
  |                |                       |                    |
  |-- user.adopt ->|                       |                    |
  |                | waits until ready,    |                    |
  |                | checks the query      |                    |
  |                |-- user.join --------->|                    |
  |                |                       | admits the         |
  |                |                       | invitation         |
  |                |<-- user.carry_join ---|                    |
  |                | steps (1) and (2)     |                    |
  |                | of the join diagram   |                    |
  |                |                       |                    |
  |                | [A] the user calls,   |                    |
  |                | this node holds the   |                    |
  |                | user key: it signs    |                    |
  |                | as the user (3)       |                    |
  |                |                       |                    |
  |                | [C] this node or its  |                    |
  |                | manager calls, this   |                    |
  |                | node holds            |                    |
  |                | ManageSwarm: it signs |                    |
  |                | as the issuer, with   |                    |
  |                | its node key (3)      |                    |
  |                |                       |                    |
  |                | [B] any other call:   |                    |
  |                |.. sync ...................................>|
  |                |                       |                    | the user:
  |                |                       |                    | answer_request
  |                |                       |                    | approve (3)
  |                |<.. sync ...................................|
  |                |                       |                    |
  |                | [A], [B] or [C]:      |                    |
  |                | assembles (4)         |                    |
  |                |-- membership, eos --->|                    |
  |                |                       | claims it          |
  |                |<-- membership --------|                    |
  |<-- membership -|                       |                    |
```

The call takes branch [A] when the caller is the user and this node holds the user key: the call is the user's approval. It takes branch [C] when the caller is this node or its manager and this node holds ManageSwarm: the proposal of step (1) is a contract from this node, not from the user, and this node signs it as the issuer, so no user key signs and no approval is needed. In every other case it takes branch [B]: the request waits until it is approved with the user key, with [`user.answer_request`](user.answer_request.md) on a node that holds the key. [User State](../../../topics/user-state.md#a-node-and-its-user) draws the states `node` passes through.

## Arguments

* node (string8, required) – The node to bring into the swarm, as a hex public key or a name, resolved as [`dir.resolve`](../../dir/ops/dir.resolve.md) does.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `no active contract` if this node has no active contract.
* An `error_message` reading `unknown identity` if `node` does not resolve.
* An `error_message` reading `zero identity` if `node` resolves to the anonymous identity.
* An `error_message` reading `cannot join self` if `node` names this node.
* An `error_message` reading `not permitted` if the caller does not hold `mod.user.adopt_node_action`.
* An `error_message` reading `identity expelled from swarm` if this node holds a ban of `node`.
* An `error_message` reading `node is already a swarm member` if SwarmState holds a membership of `node` that is in force.
* An `error_message` reading `route not found` if this node knows no route to `node` after the wait.
* An error that `user.join` answers on `node`: `node already claimed`, `not permitted`, `identity expelled from swarm`, `carrier shows no membership of its own`, `membership does not match the join`, `carrier ended the join without a membership`, `too many open join requests` or `request expired`, with the text it has there.
* An `error_message` if `node` cannot be reached, or if answering the request fails.
* A `mod.auth.signed_contract` object holding the membership of `node`.

## Examples

The user adopts a node on a node that holds the user key. The call approves the request:

```shellsession
$ astral-query user.adopt -node 02c4... -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```

The node adopts a node under its own token, on a node that holds ManageSwarm. This node issues the membership and signs it with its node key, and no user key signs:

```shellsession
$ astral-query user.adopt -node 02c4... -out json
{"Type":"mod.auth.signed_contract","Object":{"Contract":{"Issuer":"03b1...","Subject":"02c4...",...},...}}
```
