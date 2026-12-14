# user.join

Join the swarm of a user through `node`, a member of that swarm, its carrier. This node has no active contract. It asks `node` to carry the join with [`user.carry_join`](user.carry_join.md), as itself, with the `Network` [`Zone`](../../../core-definitions/zone.md), and stays connected while the membership's issuer answers. The reply is the membership, which this node holds as its active contract. A member of the swarm can start the join instead: [`user.adopt`](user.adopt.md) on the member asks this node to join through it ([Invitation](#invitation)).

The join runs in these steps, each on an object that `node` sends:

1. `node` sends its chain, root first, then its own membership, each a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) ([`user.carry_join`](user.carry_join.md)). This node checks each contract as it arrives: both signatures verify, and it is a Membership, carrying the member permit alone, or a ManageSwarm contract. The issuer of the root is the user whose swarm this node joins. A contract that another node issued counts only when that node's Membership and ManageSwarm contract came earlier in the stream, each in force and expiring no earlier than it, at most three node-issued links from the user ([Memberships](../README.md#memberships)). The stream's first Membership whose subject is `node` ends the chain. Any other object, or a chain that breaks these rules, ends the join with `carrier shows no membership of its own`. A node that holds an expulsion of itself by the user ends the join with `identity expelled from swarm`. A carrier whose membership the user issued, and that issues none, sends its membership alone.
2. `node` sends the `mod.user.signed_join_request` it filed for this node, then a `mod.user.signed_contract_proposal`, the proposal of this node's membership. This node signs the contract of the proposal with its node key, as subject, and sends the signature back. It signs only a contract with this node as subject, the member permit alone and the join request as `RequestID`, whose issuer is the user, or `node` when the chain held `node`'s own ManageSwarm contract. Any other proposal ends the join with `membership does not match the join`.
3. `node` sends the answers to the request as they arrive. This node ignores them: a decline does not end the join.
4. `node` sends this node's membership once SwarmState holds it: the contract of the proposal with this node's signature and its issuer's. The user signs it by approving the request with [`user.answer_request`](user.answer_request.md), or `node` signs it as the issuer when a [`user.adopt`](user.adopt.md) on `node` started the join. This node accepts it when it is the membership asked for, both signatures verify, and it is in force. The node adds the chain of step 1 to its SwarmState, stores the user, the issuer of the chain's root, as its swarm's user, sets the membership as its active contract and answers it. After that, the node follows the SwarmState of its linked peers, `node` among them ([`user.follow_swarm_state`](user.follow_swarm_state.md)).

A carrier that holds this node's membership in force sends it at once after its own, with no request and no proposal, and the join ends with it. This node accepts a membership that a node issued only from that node as its carrier.

[user, Joins](../README.md#joins) draws the join as a diagram, from this node's caller to the node that signs as the membership's issuer.

The join ends in these cases:

* The issuer's signature completes the membership, and this node claims it.
* The request's `Timeout`, 1 hour after its `FiledAt`, passes before then: the carrier answers `request expired`.
* The caller disconnects: the operation stops, and the join keeps no state on this node. The next `user.join` through the same carrier re-attaches to the same request.
* The carrier refuses, or sends an object that the steps above reject.

A join through another carrier is a new request. A decline of the request does not end the join: the user may still approve the request until its `Timeout`.

The node refuses the query in these cases, in this order:

* The query is no invitation, and the caller is neither the node nor the node's
  [manager](../../sys/README.md#manager): answered with `not permitted`. A
  local caller that presents no identity is rewritten to the node's identity.
  The manager calls with its App token. The caller is checked before the
  origin: the invitation is the only network query the operation admits, so a
  caller that does not invite has no origin worth naming.
* The query is no invitation, and its origin is `network`, `mcp` or any origin
  other than local: answered with an `error_message` reading
  `origin not allowed: <origin>`.
* The node has an active contract: answered with an `error_message` reading
  `node already claimed`.
* `node` does not resolve: answered with an `error_message` reading
  `unknown identity`.
* `node` resolves to the anonymous identity: answered with `zero identity`.
* `node` names this node: answered with `cannot join self`.

The node adds the `Network` zone to its own query. A session without a token
reaches no other node, and still joins through this operation where the gate
admits it.

The default gate admits `user.join` on an `unclaimed` node from a session with
a token, and refuses it on a `fresh` node and from a session without a token
([Gate](../../apphost/README.md#gate)).

The join needs a route to the swarm node. Before the request the node looks
for one:

* A link to the swarm node, or an endpoint the node resolves for it, is a
  route, and the node sends the request at once.
* Otherwise the node broadcasts a
  [`mod.nearby.scan_message`](../../nearby/types/mod.nearby.scan_message.md)
  and waits up to 3 seconds, or to the query's deadline when that comes
  first. It checks for a route every 250 milliseconds and sends the request
  as soon as one appears, or when the wait ends without one. A node in
  Silent mode sends no scan and still waits.

While `user.join` runs, the node recognises the swarm node on a shared local
network through [`nearby`](../../nearby/README.md): its `user` module opens a
[`mod.nearby.stealth_hint`](../../nearby/types/mod.nearby.stealth_hint.md)
with the identity of the swarm node `node` names. A hint that opens names that
node and the user the hint carries. nearby then checks the status proof's
nonce and verifies its signature under the swarm node's key, as for every
recognised status, opens the sealed listen ports with the swarm node's
identity, and resolves the swarm node at the status's source IP on the `tcp`
and `kcp` ports the status carries, `1791` and `1792` when it carries none. A
swarm node in Visible mode names
itself in its profile and resolves the same way. A swarm node in Silent mode
answers no scan.

* The node opens hints with the swarm node's identity only, and only while
  `user.join` runs. A node with an active contract never opens a hint with a
  node identity.
* The node learns the swarm node's user identity from the hint before the
  swarm node admits it. Any node that knows a node identity can learn its
  user identity this way.

Elsewhere the swarm node provides the route. The default gate refuses
[`nodes.add_endpoint`](../../nodes/ops/nodes.add_endpoint.md) on an
`unclaimed` node, so this node cannot add the swarm node's endpoint before the
claim. The swarm node opens a link to this node with
[`nodes.new_link`](../../nodes/ops/nodes.new_link.md), and the join travels
over it. A swarm node on another network and one in Silent mode are reached
this way.
[User and Swarm, The route between the nodes](../../../topics/user-and-swarm.md#the-route-between-the-nodes)
shows the commands.

## Invitation

A node without an active contract, `fresh` or `unclaimed`, also admits a query
from the carrier it names. A query that arrives over a link from the node that
`node` resolves to is an invitation: the carrier asks this node to join through
itself. A local session, and a remote `bind_http` client ([HTTP
Transport](../../../topics/http-transport.md)), are not, whatever their caller.
[`user.adopt`](user.adopt.md) on the carrier sends it, as the carrier, with the
carrier as `node`. The join then runs as
above. This node still signs the proposal of its own membership, and the user,
or the carrier as a node that holds ManageSwarm, still signs it as the issuer,
so an invitation adds no way around SwarmState.

The invitation arrives over a link, not through an apphost session, so the
default gate ([Gate](../../apphost/README.md#gate)) does not judge it. A query
from any other caller, or by any other route, is no invitation, and the refusals
above apply to it.

The node refuses an invitation in these cases, in this order:

* The node has an active contract: answered with an `error_message` reading
  `node already claimed`.
* The node's [nearby mode](../../nearby/types/mod.nearby.mode.md) is Silent:
  answered with `not permitted`. An operator who chose Silent is not adopted.

A node that holds an expulsion of itself by the user, the issuer of the root of
the carrier's chain, refuses the join as step 1 says.

## Arguments

* node (string8, required) – The carrier: a member of the swarm to join, as a hex public key or a name, resolved as
  [`dir.resolve`](../../dir/ops/dir.resolve.md) does.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The query is answered with the `error_message` named in the cases above.
Otherwise the operation returns one of:
* A `mod.auth.signed_contract` holding the membership. The node holds it as its
  active contract.
* An `error_message` reading `carrier shows no membership of its own` if the carrier's chain or its own membership fails the check of the first step, with the reason after a colon when a signature fails.
* An `error_message` reading `membership does not match the join` if a proposal or a membership is not the one the join asks for, with the difference after a colon.
* An `error_message` reading `carrier ended the join without a membership` if the stream of `user.carry_join` ends with no membership of this node.
* An `error_message` reading `route not found` if this node knows no route to
  the swarm node after the wait.
* An `error_message` reading `identity expelled from swarm` if this node holds an expulsion of itself by the user, the issuer of the root of the carrier's chain.
* An error the carrier's `user.carry_join` answers: `not permitted`, `no active contract`, `identity expelled from swarm`, `caller is already a swarm member`, `too many open join requests` or `request expired`.
* An `error_message` if the carrier cannot be reached, or if signing, storing
  or claiming the membership fails.

## Examples

```shellsession
$ astral-query user.join -node 03b1... -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```
