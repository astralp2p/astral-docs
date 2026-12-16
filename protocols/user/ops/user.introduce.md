# user.introduce

Make this node and the node `identity` names meet through SwarmState. This node reads the named node's SwarmState and presents its own membership first in that read. The named node admits that membership and then follows this node's SwarmState, as it follows every member. Each node then holds the other's membership, admitted by its signatures and its anchor, and their rosters list each other. The operation pushes no contract and the named node accepts none: every entry a node admits arrives through a read, which the node itself makes or which it answers ([user, Synchronisation](../README.md#synchronisation)). The reply is an `ack`.

`user.introduce` is for two members of one swarm that no member links yet, such as two nodes that share no peer. A node without an active contract enters through [`user.join`](user.join.md) or [`user.adopt`](user.adopt.md) ([Joins](../README.md#joins)). A node claimed again with the user's words holds an active contract: the user key, which that node holds, signed its new membership. `user.introduce` on that node for a member, or on a member for that node, takes the node into the swarm, because a membership the user key issued rests on the user ([user, Admission](../README.md#admission)).

The caller must hold [`mod.user.admin_swarm_action`](../types/mod.user.admin_swarm_action.md) over `identity`, and the user must not have expelled the caller. The user holds the action, and an identity holds it only through a contract chain from the user (no power permit grants it).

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
2. This node reads the named node's SwarmState as itself with [`user.follow_swarm_state`](user.follow_swarm_state.md), `membership` set to `true`. The read goes over a link to the named node, which it opens unless the two are linked already. This node sends its own membership as the first object of the read, in the shape [`user.carry_join`](user.carry_join.md) uses when it sends the carrier's membership first. A node serves the read only to a member ([user, Synchronisation](../README.md#synchronisation)), and the named node need not hold this node's membership before it. The named node checks the presented membership as it checks every entry and stores it when it rests on the user key or on a manager node ([user, Admission](../README.md#admission)). A membership that a manager node issued is stored only when the named node holds the Membership of that manager node from the user. Then the named node authorizes the read. A refusal ends the operation with that refusal. The presented membership is part of a read the named node answers, and it is no push.
3. This node follows the named node's SwarmState, as it follows every linked node, and reads the entries it lacks with [`user.read_swarm_state_entry`](user.read_swarm_state_entry.md). Among them is the named node's membership.
4. The named node now counts this node as a member, and follows this node's SwarmState in the same way. While this node lacks the named node's membership, this node refuses that follow, and the named node reopens it after a delay that starts at 1 second and doubles ([user, Synchronisation](../README.md#synchronisation)). Only this node presents a membership: the named node's follow presents none.
5. When this node counts the named node as a member of its local swarm, this node answers `ack`. By then the named node holds this node's membership too.

The steps after the checks share one bound of 30 seconds: the route, the read and the wait for the named node's membership. When the bound passes before step 5, the operation answers an `error_message`.

After the `ack` each node lists the other among the members of its local swarm. The named node may still be reading this node's other entries. The follow that every node keeps with each linked node carries them, and the entries either node adds later. The named node passes this node's membership on to its own peers through SwarmState, so the other members learn it from there.

## Gate

The default gate admits `user.introduce` on a `claimed` node from a session with a token. The gate refuses it on a `fresh` or `unclaimed` node and from a session without a token ([Gate](../../apphost/README.md#gate)). An `apphost.yaml` that replaces the `claimed` list of `gate.states` lists `user.introduce` for the op to run.

`gate.tokenless` never lists `user.introduce`: a session without a token acts as the node, and an entry would let every local program run the operation as the node.

## Disclosure

The named node reads the issuer of this node's membership, the user or a manager node, from the membership this node presents in the read, also when the named node is outside the swarm. A node outside the swarm does not store the membership, refuses the read, and the operation ends with an error.

## Sequence

The diagram draws an introduction that the named node, B, admits. The solid arrows between A and B are the read of [`user.follow_swarm_state`](user.follow_swarm_state.md) that presents this node's membership; dotted arrows are the follows each node then keeps with the other ([user, Synchronisation](../README.md#synchronisation)).

```text
Caller               A, this node                         B, the named node
  |                     |                                     |
  |-- user.introduce -->|                                     |
  |                     | checks the query; a bound           |
  |                     | of 30 s starts                      |
  |                     |-- user.follow_swarm_state --------->|
  |                     |   with membership=true              |
  |                     |-- A's membership, first ----------->|
  |                     |                                     | adds it if it is
  |                     |                                     | A's; then checks
  |                     |                                     | see_swarm for A
  |                     |<-- first entry ID, or eos ----------|
  |                     | stops reading                       |
  |                     |.. A follows B for B's membership ..>|
  |                     |<.. B follows A, a member now .......|
  |                     | waits until B is a member,          |
  |                     | checking every 250 ms               |
  |<-- ack -------------|                                     |
```

When B refuses the read, B answers `not permitted` in place of the first entry ID, and the operation ends with that refusal. When the bound of 30 seconds passes before this node counts B as a member, the operation answers the `error_message` that starts with `wait for the membership of`. [User State](../../../topics/user-state.md#swarmstate-entries) draws the entries the two nodes then pull from each other.

## Arguments

* identity (string8, required) – The node to introduce this node to: a hex public key or a name, resolved as [`dir.resolve`](../../dir/ops/dir.resolve.md) does. The named node is normally a running member of the user's swarm.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The query is answered with the `error_message` named in the cases above. Otherwise the operation returns one of:
* An `ack` once this node counts the named node as a member. The named node holds this node's membership by then.
* An `error_message` reading `route not found` if this node knows no route to the named node after the wait.
* An `error_message` if this node cannot link to the named node, or if the named node refuses the read or does not answer it.
* An `error_message` that starts with `wait for the membership of` if this node does not count the named node as a member within the bound of 30 seconds.

## Examples

```shellsession
$ astral-query user.introduce -identity 03b1... -out json
{"Type":"ack","Object":null}
```
