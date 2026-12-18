# user.adopt

Bring `node`, a node without an active contract, into the swarm of this node's user, through this node as its carrier. This node asks `node`, as itself, to run [`user.join`](user.join.md) through this node, with the `powers` the caller names, and carries the join with [`user.carry_join`](user.carry_join.md). The reply is the Membership, which `node` holds as its active contract. It carries the [swarm member](../types/mod.user.swarm_member_role.md) role and the highest role of `powers`.

The adoption is a join that the carrier starts. It adds no entry and no signature of its own: `node` signs the proposal of its Membership, and the issuer of the Membership signs the approval ([Joins](../README.md#joins)).

The operation runs in these steps:

1. This node resolves `node` and looks for a route to it, as [`user.join`](user.join.md) does for its carrier: a link to `node`, or an endpoint this node resolves for it, is a route, and otherwise this node broadcasts a [`mod.nearby.scan_message`](../../nearby/types/mod.nearby.scan_message.md) and waits up to 3 seconds, or to the query's deadline when that comes first. A route that this node does not find comes from [`nodes.add_endpoint`](../../nodes/ops/nodes.add_endpoint.md) or [`nodes.new_link`](../../nodes/ops/nodes.new_link.md) on this node.
2. This node sends `node` a `user.join` query as itself, with this node as the carrier and `powers`. `node` admits it as an invitation ([user.join, Invitation](user.join.md#invitation)) when it arrives over a link from the carrier it names, while `node` holds no active contract and its nearby mode is not Silent.
3. The join runs as `user.join` describes it. `node` calls [`user.carry_join`](user.carry_join.md) on this node, which files the join request for `node` and a proposal of its Membership with the roles of `powers`, and `node` signs the proposal. Before it signs, `node` reads this node's membership, and a node that holds an expulsion of itself by the user of the swarm refuses the join with `identity expelled from swarm`. The request and the proposal are filed by then and stay in SwarmState.
4. The issuer of the proposal approves the request with [`user.answer_request`](user.answer_request.md): the user, or this node when it issued the proposal ([user, Joins](../README.md#joins)). When the caller is the user and this node can sign as that issuer, this node answers the request itself as soon as `node` has signed, and the call is the user's approval. When the caller is this node, which holds the swarm manager role, and this node issued the proposal, this node answers the request itself with its own key as soon as `node` has signed. The call of the node never answers with the user key. A key that a signer holds, such as a Coldcard's, signs after the user presses the device. In any other case the request stays open until the issuer answers it on a node that can sign with its key: a caller other than the user and the node, a holder of the swarm manager role among them; the node when the user is the issuer; and a node that does not hold the user key when the user is the issuer.
5. With both signatures of the Membership in SwarmState, this node hands `node` its Membership. `node` stores it, claims itself with it and answers it to this node, which returns it.

The operation ends in these cases:

* The issuer's answer completes the Membership: this node returns it.
* The request's `Timeout`, 1 hour after its `FiledAt`, passes before then: the operation answers `request expired`.
* The caller disconnects: the operation stops and keeps no state. The request stays in SwarmState, and the issuer may still answer it until its `Timeout`. The next `user.adopt` of `node` with the same `powers`, in any order, re-attaches to the same request.
* `node` refuses the invitation, or its join ends with an error.

A decline of the request does not end the operation: the issuer may still approve the request until its `Timeout`.

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`. A swarm member that relays the query as the user could otherwise add any node to the swarm.

Right after a start the operation waits until this node has loaded SwarmState before it checks the query. The operation refuses the query in these cases, in this order:

* The origin is `network`: answered `origin not allowed: network`.
* This node has no active contract: answered `no active contract`.
* `powers` names a word that is not a power, or a power twice: answered `"<word>" is not a power` or `power "<word>" named twice`, where `<word>` is the first word at fault once the list is sorted by bytes, in double quotes with a backslash escape for each character that does not print.
* `node` does not resolve: answered `unknown identity`.
* `node` resolves to the anonymous identity: answered `zero identity`.
* `node` names this node: answered `cannot join self`.
* The caller is not authorized: answered `not permitted`. `node` is resolved before the caller is authorized.
* This node holds a ban of `node`, because the user has expelled it: answered `identity expelled from swarm`.
* SwarmState holds a membership of `node` that is in force: answered `node is already a swarm member`.

`node` can still refuse the invitation: it answers `node already claimed` when it holds an active contract, whoever the user is, and `not permitted` when its nearby mode is Silent. A node that holds an expulsion of itself by the user whose swarm it is asked to join admits the invitation and refuses the join in step 3 with `identity expelled from swarm`, after this node has filed the request and the proposal. A refusal reaches the caller as the error `node` answers to `user.join`.

## Gate

The default gate admits `user.adopt` on a `claimed` node from a session with a token: the `claimed` list of `gate.states` lists `*`. The gate refuses it on a `fresh` or `unclaimed` node and from a session without a token ([Gate](../../apphost/README.md#gate)). An `apphost.yaml` that replaces the `claimed` list of `gate.states` lists `user.adopt` for the op to run.

`gate.tokenless` does not list `user.adopt`, so a session without a token never reaches it.

## Sequence

The adoption is the join of [user, Joins](../README.md#joins) started from the other end. This node, the adopter, asks `node` to run [`user.join`](user.join.md) through it, and `node` then calls [`user.carry_join`](user.carry_join.md) on this node. The numbers name the steps of the join diagram there, and dotted arrows are the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)). After step (2) the call takes one of two branches, [A] or [B], and both end in step (4).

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
  |                | [A] an approving      |                    |
  |                | call, this node can   |                    |
  |                | sign as the issuer:   |                    |
  |                | it answers (3)        |                    |
  |                |                       |                    |
  |                | [B] any other call:   |                    |
  |                |.. sync ...................................>|
  |                |                       |                    | the user:
  |                |                       |                    | answer_request
  |                |                       |                    | approve (3)
  |                |<.. sync ...................................|
  |                |                       |                    |
  |                | [A] or [B]:           |                    |
  |                | assembles (4)         |                    |
  |                |-- membership, eos --->|                    |
  |                |                       | claims it          |
  |                |<-- membership --------|                    |
  |<-- membership -|                       |                    |
```

The call takes branch [A] in two cases. The caller is the user and this node can sign as the issuer of the proposal, with its own key or the user key: the call is the user's approval. Or the caller is this node, which holds the swarm manager role, and this node is the issuer of the proposal: this node signs with its own key. In every other case it takes branch [B]: the request waits until the issuer answers it with [`user.answer_request`](user.answer_request.md) on a node that holds its key. [User State](../../../topics/user-state.md#a-node-and-its-user) draws the states `node` passes through.

## Authorization

Asks [`mod.user.adopt_node_action`](../types/mod.user.adopt_node_action.md)`{NodeID, Powers}`, with `node` as `NodeID` and the roles of `powers` as `Powers`, before it invites `node`. If no row passes, it returns `error_message` `not permitted`. When the caller is the user or this node, this node then answers the join request itself: it asks [`mod.user.adopt_node_action`](../types/mod.user.adopt_node_action.md)`{NodeID, Powers}` for the issuer of the proposal that `node` signed, before it signs the Membership as that issuer. If no row passes there, it signs nothing, and the request waits for [`user.answer_request`](user.answer_request.md). A query of origin `network` is answered `origin not allowed: network` before the first ask.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `!Powers.Contains(swarm_manager_role)` && `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Arguments

* node (string8, required) – The node to bring into the swarm, as a hex public key or a name, resolved as [`dir.resolve`](../../dir/ops/dir.resolve.md) does.
* powers (string8) – The powers to give `node` besides its Membership, as a comma list of words: `manage_swarm` and `manage_user_data`. Empty (the default) gives the Membership alone. The issuer approves a Membership with the swarm member role and the highest role of the powers, or declines: `manage_swarm` names the swarm manager role and `manage_user_data` the swarm trusted member role. A request for `manage_swarm` is approved by the user alone.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `no active contract` if this node has no active contract.
* An `error_message` reading `unknown identity` if `node` does not resolve.
* An `error_message` reading `zero identity` if `node` resolves to the anonymous identity.
* An `error_message` reading `cannot join self` if `node` names this node.
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `error_message` reading `identity expelled from swarm` if this node holds a ban of `node`.
* An `error_message` reading `node is already a swarm member` if SwarmState holds a membership of `node` that is in force.
* An `error_message` reading `"<word>" is not a power` or `power "<word>" named twice` if `powers` names a word that is not a power, or a power twice.
* An `error_message` reading `route not found` if this node knows no route to `node` after the wait.
* An error that `user.join` answers on `node`: `node already claimed`, `not permitted`, `identity expelled from swarm`, `carrier shows no membership of its own`, `membership does not match the join`, `carrier ended the join without a membership`, `too many open join requests` or `request expired`, with the text it has there.
* An `error_message` if `node` cannot be reached, or if answering the request fails.
* A `mod.auth.signed_contract` object holding the Membership of `node`.

## Examples

The user adopts a node on a node that holds the user key. The call approves the request:

```shellsession
$ astral-query user.adopt -node 02c4... -powers manage_swarm,manage_user_data -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```

The node adopts a node, with its own token, on a node whose Membership carries the swarm manager role. This node issues the Membership and approves the request with its own key:

```shellsession
$ astral-query user.adopt -node 02c4... -powers manage_user_data -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```
