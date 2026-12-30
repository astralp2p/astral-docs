# user.introduce

Make this node and the node `identity` names meet through SwarmState. The two nodes exchange their memberships with [`user.exchange_membership`](user.exchange_membership.md): this node sends its own, and the named node admits it and answers its own. Each node then holds the other's membership, admitted by its signatures and its anchor, follows the other's SwarmState as it follows every member, and their rosters list each other. The operation pushes no contract and the named node accepts none: every entry a node admits arrives through a query, which the node itself makes or which it answers ([user, Synchronisation](../README.md#synchronisation)). The reply is an `ack`.

`user.introduce` is for two members of one swarm that no member links yet, such as two nodes that share no peer. A node without an active contract enters through [`user.join`](user.join.md) or [`user.adopt`](user.adopt.md) ([Joins](../README.md#joins)). A node claimed again with the user's words holds an active contract: the user key, which that node holds, signed its new membership. `user.introduce` on that node for a member, or on a member for that node, takes the node into the swarm, because a membership the user key issued rests on the user ([user, Admission](../README.md#admission)).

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
2. This node calls [`user.exchange_membership`](user.exchange_membership.md) on the named node as itself and sends its own membership. The query goes over a link to the named node, which it opens unless the two are linked already. The named node checks that membership as it checks every entry and stores it when it rests on the user key or on a manager node ([user, Admission](../README.md#admission)). A membership that a manager node issued is stored only when the named node holds the Membership of that manager node from the user. Then the named node authorizes this node under `mod.user.see_swarm_action` and answers its own membership. A refusal ends the operation with that refusal.
3. This node adds the named node's membership as it adds every entry, and follows the named node's SwarmState, as it follows every linked node. A membership that rests on a manager node this node lacks is not admitted yet; the follow reads the entries this node lacks with [`user.read_swarm_state_entry`](user.read_swarm_state_entry.md), and among them is the Membership of that manager node.
4. The named node now counts this node as a member, and follows this node's SwarmState in the same way.
5. When this node counts the named node as a member of its local swarm, checking every 250 milliseconds, this node answers `ack`. By then the named node holds this node's membership too.

The steps after the checks share one bound of 30 seconds: the route, the exchange and the wait for the named node's membership. When the bound passes before step 5, the operation answers an `error_message`.

After the `ack` each node lists the other among the members of its local swarm. The named node may still be reading this node's other entries. The follow that every node keeps with each linked node carries them, and the entries either node adds later. The named node passes this node's membership on to its own peers through SwarmState, so the other members learn it from there.

## Gate

The default gate admits `user.introduce` on a `claimed` node from a session with a token. The gate refuses it on a `fresh` or `unclaimed` node and from a session without a token ([Gate](../../apphost/README.md#gate)). An `apphost.yaml` that replaces the `claimed` list of `gate.states` lists `user.introduce` for the op to run.

`gate.tokenless` never lists `user.introduce`: a session without a token acts as the node, and an entry would let every local program run the operation as the node.

## Disclosure

The named node reads the issuer of this node's membership, the user or a manager node, from the membership this node sends in the exchange, also when the named node is outside the swarm. A node outside the swarm does not store the membership, refuses the exchange, and the operation ends with an error.

## Sequence

The diagram draws an introduction that the named node, B, admits. The solid arrows between A and B are the exchange of [`user.exchange_membership`](user.exchange_membership.md); dotted arrows are the follows each node then keeps with the other ([user, Synchronisation](../README.md#synchronisation)).

```text
Caller               A, this node                         B, the named node
  |                     |                                     |
  |-- user.introduce -->|                                     |
  |                     | checks the query; a bound           |
  |                     | of 30 s starts                      |
  |                     |-- user.exchange_membership ------->|
  |                     |-- A's membership ------------------>|
  |                     |                                     | adds it if it is
  |                     |                                     | A's; then checks
  |                     |                                     | see_swarm for A
  |                     |<-- B's membership ------------------|
  |                     | adds it                             |
  |                     |.. A follows B ......................>|
  |                     |<.. B follows A, a member now .......|
  |                     | waits until B is a member,          |
  |                     | checking every 250 ms               |
  |<-- ack -------------|                                     |
```

When B refuses the exchange, B answers `not permitted` in place of its membership, and the operation ends with that refusal. When the bound of 30 seconds passes before this node counts B as a member, the operation answers the `error_message` that starts with `wait for the membership of`. [User State](../../../topics/user-state.md#swarmstate-entries) draws the entries the two nodes then pull from each other.

## Authorization

Asks [`mod.user.introduce_node_action`](../types/mod.user.introduce_node_action.md)`{SubjectID}`, with the node `identity` names as `SubjectID`, before it exchanges memberships with that node. If no row passes, it returns `error_message` `not permitted`. A caller that the user has expelled is answered `not permitted` too, whatever the rows say. A query of origin `network` is answered `origin not allowed: network` before the ask.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |

## Arguments

* identity (string8, required) – The node to introduce this node to: a hex public key or a name, resolved as [`dir.resolve`](../../dir/ops/dir.resolve.md) does. The named node is normally a running member of the user's swarm.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The query is answered with the `error_message` named in the cases above. Otherwise the operation returns one of:
* An `ack` once this node counts the named node as a member. The named node holds this node's membership by then.
* An `error_message` reading `route not found` if this node knows no route to the named node after the wait.
* An `error_message` if this node cannot link to the named node, or if the named node refuses the exchange or does not answer it.
* An `error_message` that starts with `wait for the membership of` if this node does not count the named node as a member within the bound of 30 seconds.

## Examples

```shellsession
$ astral-query user.introduce -identity 03b1... -out json
{"Type":"ack","Object":null}
```
