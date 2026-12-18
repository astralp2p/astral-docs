# user.join

Join the swarm of a user through `node`, a member of that swarm, its carrier. This node has no active contract. It asks `node` to carry the join with [`user.carry_join`](user.carry_join.md), as itself, with the `Network` [`Zone`](../../../core-definitions/zone.md), and stays connected while the issuer answers. The reply is the Membership, which this node holds as its active contract. It carries the [swarm member](../types/mod.user.swarm_member_role.md) role and the highest role of the `powers` it asked for. A member of the swarm can start the join instead: [`user.adopt`](user.adopt.md) on the member asks this node to join through it ([Invitation](#invitation)).

The join runs in these steps, each on an object that `node` sends:

1. `node` sends its own membership, a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md). When a manager node issued it, `node` sends first the Membership of that issuer from the user, which carries the [swarm manager](../types/mod.user.swarm_manager_role.md) role. This node accepts the Membership of the issuer when it carries that role and both signatures verify. This node accepts the membership of `node` when its subject is `node`, it is a Membership ([user, Memberships](../README.md#memberships)), both signatures verify, and its issuer is the subject of the Membership sent before it, when one is sent. Any other membership ends the join with `carrier shows no membership of its own`. The issuer of the membership sent first is the user whose swarm this node joins. A node that holds an expulsion of itself by that user ends the join with `identity expelled from swarm`.
2. `node` sends the `mod.user.signed_join_request` it filed for this node, then a `mod.user.signed_contract_proposal` of its Membership. This node signs the contract of the proposal with its node key, as subject, and sends the signature back. It checks only that the issuer is the user it joins or `node`, the subject is this node and the `RequestID` is the join request the carrier sent. It checks no clause. A proposal that fails a check ends the join with `membership does not match the join`.
3. `node` sends the answers to the request as they arrive. This node ignores them: a decline does not end the join.
4. `node` sends this node's Membership once SwarmState holds it: the contract of the proposal with this node's signature and its issuer's. The issuer, the user or `node`, signs it by approving the request with [`user.answer_request`](user.answer_request.md). This node accepts it when it is the Membership asked for, both signatures verify, and it is in force. The node stores the Membership, sets it as its active contract and answers it. When `node` issued the Membership, this node adds the membership of `node`, then its own, to its SwarmState, because SwarmState admits a Membership that a manager node issued only with the Membership of its issuer. After that, the node follows the SwarmState of its linked peers, `node` among them ([`user.follow_swarm_state`](user.follow_swarm_state.md)).

A carrier that holds this node's Membership in force sends it at once after its own, with no request and no proposal, and the join ends with it.

[user, Joins](../README.md#joins) draws the join as a diagram, from this node's caller to the node that signs the Membership.

The join ends in these cases:

* The issuer's answer completes the membership, and this node claims it.
* The request's `Timeout`, 1 hour after its `FiledAt`, passes before then: the carrier answers `request expired`.
* The caller disconnects: the operation stops, and the join keeps no state on this node. The next `user.join` through the same carrier with the same `powers`, in any order, re-attaches to the same request.
* The carrier refuses, or sends an object that the steps above reject.

A join through another carrier is a new request. A decline of the request does not end the join: the issuer may still approve the request until its `Timeout`.

The node refuses the query in these cases, in this order:

* The query is no invitation, and the caller is not authorized: answered with `not permitted`. A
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
* `powers` names a word that is not a power, or a power twice: answered with `"<word>" is not a power` or `power "<word>" named twice`, where `<word>` is the first word at fault once the list is sorted by bytes, in double quotes with a backslash escape for each character that does not print.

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
carrier as `node` and the `powers` the adopter named. The join then runs as
above. This node still signs the proposal of its own Membership, and the issuer
still signs the approval, so an invitation adds no way around SwarmState.

The invitation arrives over a link, not through an apphost session, so the
default gate ([Gate](../../apphost/README.md#gate)) does not judge it. A query
from any other caller, or by any other route, is no invitation, and the refusals
above apply to it.

The node refuses an invitation in these cases, in this order:

* The node has an active contract: answered with an `error_message` reading
  `node already claimed`.
* The node's [nearby mode](../../nearby/types/mod.nearby.mode.md) is Silent:
  answered with `not permitted`. An operator who chose Silent is not adopted.

The refusal of invalid `powers` applies to an invitation as to any query. A
node that holds an expulsion of itself by the user of the swarm
refuses the join as step 1 says.

## Authorization

A query that is no invitation: asks [`mod.user.claim_node_action`](../types/mod.user.claim_node_action.md)`{}` before it checks the origin and joins. If no row passes, it returns `error_message` `not permitted`. An invitation: asks nothing. A query is an invitation only when its caller is the node that `node` resolves to and it arrives over a link from that node. A query that is no invitation and whose origin is not local is answered `origin not allowed: <origin>` after the ask. An invitation is answered `not permitted` while this node's nearby mode is Silent.

| Module | Who passes? |
|--------|-------------|
| user | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* node (string8, required) – The carrier: a member of the swarm to join, as a hex public key or a name, resolved as
  [`dir.resolve`](../../dir/ops/dir.resolve.md) does.
* powers (string8) – The powers asked for besides the Membership, as a comma list of words: `manage_swarm` and `manage_user_data`. Empty (the default) asks for the Membership alone. The issuer approves a Membership with the swarm member role and the highest role of the powers, or declines: `manage_swarm` names the [swarm manager](../types/mod.user.swarm_manager_role.md) role and `manage_user_data` the [swarm trusted member](../types/mod.user.swarm_trusted_member_role.md) role. A request for `manage_swarm` is approved by the user alone.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The query is answered with the `error_message` named in the cases above.
Otherwise the operation returns one of:
* A `mod.auth.signed_contract` holding the Membership. The node holds it as its
  active contract.
* An `error_message` reading `carrier shows no membership of its own` if the carrier's own membership fails the check of the first step, with the reason after a colon when a signature fails.
* An `error_message` reading `membership does not match the join` if a proposal or a membership is not the one the join asks for, with the difference after a colon.
* An `error_message` reading `carrier ended the join without a membership` if the stream of `user.carry_join` ends with no membership of this node.
* An `error_message` reading `route not found` if this node knows no route to
  the swarm node after the wait.
* An `error_message` reading `identity expelled from swarm` if this node holds an expulsion of itself by the user of the swarm.
* An error the carrier's `user.carry_join` answers: `not permitted`, `no active contract`, `identity expelled from swarm`, `too many open join requests` or `request expired`.
* An `error_message` if the carrier cannot be reached, or if signing, storing
  or claiming the membership fails.

## Examples

```shellsession
$ astral-query user.join -node 03b1... -powers manage_user_data -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```
