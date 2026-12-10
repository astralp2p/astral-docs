# user.introduce

Make this node and the node `identity` names meet: this node links to it and runs one SwarmState sync with it, in both directions at once. Each node then admits the other's membership through SwarmState, by its signatures and its anchor, and their rosters list each other. The operation pushes no contract and the named node accepts none: every entry a node admits arrives through a read that the node itself makes ([User, Synchronisation](../README.md#synchronisation)). The reply is an `ack`.

`user.introduce` is for two members of one swarm that no member links yet, such as two nodes that share no peer. It adds no node to the swarm. A node without an active contract enters through [`user.join`](user.join.md) or [`user.adopt`](user.adopt.md), and so does a node claimed again with the user's words, because no member holds its new membership ([Joins](../README.md#joins)).

The caller must hold [`mod.user.admin_swarm_action`](../types/mod.user.admin_swarm_action.md) over `identity`, and the user must not have expelled the caller. The user holds the action, and an identity holds it only through a contract chain from the user (a `privileged_member` membership does not grant it).

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`. A swarm member that relays the query as the user could otherwise make this node link and sync with any node.

The operation refuses the query in these cases, in this order:

* The origin is `network`: answered `origin not allowed: network`.
* This node has no active contract: answered `no active contract`.
* `identity` does not resolve: answered `unknown identity`.
* `identity` resolves to the anonymous identity: answered `zero identity`.
* `identity` names this node or the node's user: answered `cannot introduce to self`.
* The caller is not authorized, or the user has expelled the caller: answered `not permitted`. `identity` is resolved before the caller is authorized.
* This node's active contract has expired: answered `contract expired`.
* The user has expelled the named node: answered `identity expelled from swarm`.

The operation then runs in these steps:

1. This node looks for a route to the named node, as [`user.join`](user.join.md) does for its carrier: a link to the node, or an endpoint this node resolves for it, is a route, and otherwise this node broadcasts a [`mod.nearby.scan_message`](../../nearby/types/mod.nearby.scan_message.md) and waits up to 3 seconds, or to the query's deadline when that comes first. A route that this node does not find comes from [`nodes.add_endpoint`](../../nodes/ops/nodes.add_endpoint.md) or [`nodes.new_link`](../../nodes/ops/nodes.new_link.md) on this node.
2. This node links to the named node over the route, as itself, unless the two are linked already.
3. The two nodes read each other's SwarmState over that link: each lists the IDs of the other's entries with [`user.follow_swarm_state`](user.follow_swarm_state.md) and reads the entries it lacks with [`user.read_swarm_state_entry`](user.read_swarm_state_entry.md). A node serves both only to a member ([User, Synchronisation](../README.md#synchronisation)), and neither node need hold the other's membership before the sync. The first read in each direction therefore presents the reader's own membership, in the shape [`user.carry_join`](user.carry_join.md) uses when it sends the carrier's membership first. The serving node checks it as it checks every entry and stores it when it rests on the user key ([User, Admission](../README.md#admission)). The presented membership is part of a read the serving node answers, and it is no push.
4. When both reads have delivered the entries the other node held, this node answers `ack`.

After the `ack` each node lists the other among the members of its local swarm, and the sync that every node keeps with each linked node carries the entries either node adds later. The named node passes this node's membership on to its own peers through SwarmState, so the other members learn it from there.

## Gate

The default gate admits `user.introduce` on a `claimed` node from a session with a token. The gate refuses it on a `fresh` or `unclaimed` node and from a session without a token ([Gate](../../apphost/README.md#gate)). An `apphost.yaml` that replaces the `claimed` list of `gate.states` lists `user.introduce` for the op to run.

`gate.tokenless` never lists `user.introduce`: a session without a token acts as the node, and an entry would let every local program run the operation as the node.

## Disclosure

The named node reads this node's user from the membership this node presents in the first read, also when the named node is outside the swarm. A node outside the swarm does not store the membership, refuses the read, and the operation ends with an error.

## Arguments

* identity (string8, required) – The node to introduce this node to: a hex public key or a name, resolved as [`dir.resolve`](../../dir/ops/dir.resolve.md) does. The named node is normally a running member of the user's swarm.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The query is answered with the `error_message` named in the cases above. Otherwise the operation returns one of:
* An `ack` once the sync in both directions has delivered the entries of both nodes.
* An `error_message` reading `route not found` if this node knows no route to the named node after the wait.
* An `error_message` if this node cannot link to the named node, or if the named node refuses a read or does not answer it.

## Examples

```shellsession
$ astral-query user.introduce -identity 03b1... -out json
{"Type":"ack","Object":null}
```
