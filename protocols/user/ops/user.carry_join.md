# user.carry_join

Carry the join of the calling node into this node's swarm. The caller is a node without an active contract that runs [`user.join`](user.join.md); this node is its carrier. The operation files the join request and a proposal of the caller's membership in SwarmState, asks the caller to sign the proposal, and keeps the caller connected until SwarmState holds the membership with both signatures: the caller's and its issuer's. The issuer is the user, who answers with [`user.answer_request`](user.answer_request.md), or this node, when a [`user.adopt`](user.adopt.md) on this node by this node or its manager started the join and this node holds [ManageSwarm](../types/mod.user.manage_swarm_action.md). This node signs no other membership.

The caller must hold a link to this node. The operation is not guarded by an action: the link and the issuer's signature decide.

The operation sends these objects, in order:

1. This node's chain, root first, then this node's own membership, each a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md). The chain is the contracts that make this node's membership count when a node issued it: for each node-issued link, that link's issuer's Membership and ManageSwarm contract, each with its own chain first ([Memberships](../README.md#memberships)). When this node issues the caller's membership, the chain also holds this node's own ManageSwarm contract, with its chain. A carrier whose membership the user issued, and that issues none, sends its membership alone. The caller reads the user of the swarm from the issuer of the chain's root.
2. When SwarmState holds a membership of the caller that is in force, the caller's membership, a `mod.auth.signed_contract`, then `eos`. The operation ends. A joiner that the user approved while it was offline collects its membership this way, from any member that holds it.
3. Otherwise, the join request of the caller, a [`mod.user.signed_join_request`](../types/mod.user.signed_join_request.md).
4. While SwarmState lacks the caller's signature on the proposal, the proposal of the caller's membership, a `mod.user.signed_contract_proposal`. The caller replies with one [`mod.crypto.signature`](../types/mod.crypto.signature.md): its signature on the contract of the proposal. The operation adds the signature to SwarmState as a `mod.user.contract_signature`, which SwarmState admits only when the signature verifies against the contract.
5. Each answer to the request, as SwarmState receives it: a `mod.user.signed_approval`, a `mod.user.signed_decline`, or a `mod.user.contract_signature` on the proposal, the caller's included. An answer does not end the join.
6. The caller's membership, a `mod.auth.signed_contract` that names the request as `RequestID` and the caller as `Subject`, then `eos`.

The join request names the caller as `Joiner` and this node as `Carrier`, and has a `Timeout` 1 hour after its `FiledAt`. This node signs it. The proposal is a contract from the swarm's user to the caller, or from this node while a `user.adopt` on this node holds the node-key path for the caller ([`user.adopt`](user.adopt.md)). The contract carries the member permit alone, names the request as `RequestID`, and expires 365 days after the request's `FiledAt`. A contract from this node expires no later than this node's own Membership and ManageSwarm contract. This node proposes it. When this node issues the contract, it signs it as its issuer once the caller has signed, and the request needs no approval.

[user, Joins](../README.md#joins) draws the join as a diagram, this operation included.

This node reuses the open join request it filed for the caller, and its proposal, and files new ones otherwise. A request is open until its `Timeout` passes or SwarmState holds its result. A caller that calls again, after a restart of either node or a dropped connection, re-attaches to the same request. A new request needs room under two caps on the open requests this node carries: 4 for one caller, and 64 in all.

The wait ends when the caller disconnects, or when the request's `Timeout` passes. A decline does not end it. The issuer's signature decides whether the caller receives a Membership.

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller holds no link to this node.
* An `error_message` reading `no active contract` if this node has no active contract.
* An `error_message` reading `identity expelled from swarm` if the user has expelled the caller.
* An `error_message` reading `caller is already a swarm member` if the caller is a member of the swarm and SwarmState holds no membership of it in force.
* An `error_message` reading `too many open join requests` if a new request would pass a cap.
* An `error_message` reading `request expired` if the request's `Timeout` passes before SwarmState holds the caller's membership.
* An `error_message` if the request or the proposal cannot be filed, or the caller's signature cannot be added.
* The objects listed above, ended by an `eos` object.

## Examples

A node whose membership is in force already asks a member of its swarm for it. The member's membership is the user's, so the member sends it alone, then the caller's:

```shellsession
$ astral-query 03b1...:user.carry_join -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
{"Type":"mod.auth.signed_contract","Object":{...}}
{"Type":"eos","Object":""}
```
