# user.expel

Permanently ban the named node from the swarm and return the signed expulsion. The caller must hold [`mod.user.admin_swarm_action`](../types/mod.user.admin_swarm_action.md) over the named node. The user holds it, every node that holds [ManageSwarm](../types/mod.user.manage_swarm_action.md) holds it on every node but its own, and an identity holds it only through a contract chain from either. A Membership alone does not grant it. The user key signs the expulsion (a ManageSwarm holder's expel: pending operator decision), and the node adds it to SwarmState.

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`. A swarm member that relays the query as the user could otherwise expel any node.

The operation refuses the query in these cases, in this order:

* The origin is `network`: answered `origin not allowed: network`.
* The node has no active contract: answered `no active contract`.
* `identity` does not resolve: answered `unknown identity`.
* `identity` resolves to the anonymous identity: answered `zero identity`.
* The caller is not authorized: answered `not permitted`. `identity` is resolved before the caller is authorized.
* `identity` names the swarm's user: answered `cannot expel the swarm user`.
* This node cannot sign with the user key: answered `no signing scheme available for key <user key>: ...`, and nothing enters SwarmState. A member without the key files the expulsion with [`user.file_expel_request`](user.file_expel_request.md) instead.

After the expulsion enters SwarmState, every node that holds it bans the node: the node closes its links with it, and auth refuses the node whatever its contracts permit. The node that adds the expulsion, and every node that was linked with the expelled node when it stored the expulsion, pushes the expulsion to the expelled node once, with [`objects.push`](../../objects/ops/objects.push.md). The expelled node cannot read SwarmState any more, so the push is how it learns of its ban. It accepts only an expulsion that names it, or a node in its own chain, and that its user issued. When it accepts, it leaves the swarm: it closes its links with the members and clears its active contract. A push that the expelled node does not answer is repeated each time this node gains a new link with it.

The ban is identity-level and irreversible. The expulsion does not revoke the node's memberships.

Expelling a node also voids every node below it: a node whose Membership the expelled node issued, a node whose Membership a node issued that holds ManageSwarm only through a contract the expelled node issued, and so on down each chain ([Memberships](../README.md#memberships)). Those nodes are not banned. Their Memberships stop counting at read on every node that holds the expulsion, and the contracts that rest on them stop counting with them. Every node that stores the expulsion closes its links with each node it voids and drops it from its siblings, and pushes the expulsion once to each voided node it was linked with. A voided node accepts a pushed expulsion of a node in its own chain, and leaves the swarm as the expelled node does. A node that stores, in its own SwarmState, an expulsion that voids it leaves the swarm too. It is then `unclaimed`, and may join again.

## Sequence

The diagram draws the expulsion of X on a node that holds the user key. Step (1) runs on the node that adds the [`mod.user.signed_expulsion`](../types/mod.user.signed_expulsion.md) and on every member that stores it: the node bans X, emits [`mod.user.swarm_member_left`](../types/mod.user.swarm_member_left.md) when X was a member, and closes its links with X. The dotted arrow is the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)).

```text
Caller         Node, user key           X, expelled         Other members
  |                 |                       |                   |
  |-- user.expel -->|                       |                   |
  |                 | signs the expulsion   |                   |
  |                 | with the user key,    |                   |
  |                 | adds it to SwarmState |                   |
  |                 | (1) bans X, closes    |                   |
  |                 | the links with X      |                   |
  |                 |-- push, once -------->|                   |
  |<-- expulsion ---|                       |                   |
  |                 |                       | accepts its own   |
  |                 |                       | expulsion, closes |
  |                 |                       | member links and  |
  |                 |                       | clears its active |
  |                 |                       | contract          |
  |                 |<-- answer ------------|                   |
  |                 | refuses X's links     |                   |
  |                 |.. sync ..................................>|
  |                 |                       |                   | run (1); one
  |                 |                       |                   | linked with X
  |                 |                       |                   | pushes it too
  |                 |                       |<-- push ----------|
```

The node answers the caller once the expulsion is in SwarmState; the push to X runs aside. A node refuses X's links once X has answered a push from it, by accepting or by refusing it. When X does not answer, the push repeats the next time the node gains a link with X. X accepts only an expulsion that names it and that its user issued, and is `unclaimed` after it ([User State](../../../topics/user-state.md#a-node-and-its-user)). [`user.file_expel_request`](user.file_expel_request.md#sequence) draws the path through a request.

## Arguments

* identity (string8, required) – The node to expel, given as a hex public key or a name resolved via the directory.

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `no active contract` if the node has no active contract.
* An `error_message` reading `unknown identity` if `identity` does not resolve.
* An `error_message` reading `zero identity` if `identity` resolves to the anonymous identity.
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `error_message` reading `cannot expel the swarm user` if `identity` names the user.
* An `error_message` reading `no signing scheme available for key <user key>: ...` if this node cannot sign with the user key.
* An `error_message` if signing fails otherwise or SwarmState refuses the expulsion.
* A `mod.user.signed_expulsion` object containing the issued ban.

## Examples

```shellsession
$ astral-query user.expel -identity phone -out json
{"Type":"mod.user.signed_expulsion","Object":{...}}
```
