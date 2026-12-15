# user.carry_join

Carry the join of the calling node into this node's swarm with `powers`. The caller is a node without an active contract that runs [`user.join`](user.join.md); this node is its carrier. The operation files the join request and a proposal of the caller's Membership and of each management contract of `powers` in SwarmState, asks the caller to sign the proposals, and keeps the caller connected until SwarmState holds the Membership with both signatures: the caller's and the user's. The user answers with [`user.answer_request`](user.answer_request.md). This node signs no contract.

The caller must hold a link to this node. The operation is not guarded by an action: the link and the user's answer decide.

The operation sends these objects, in order:

1. This node's own membership, a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md). The caller reads the user of the swarm from its issuer.
2. When SwarmState holds a Membership of the caller that is in force, the caller's Membership, a `mod.auth.signed_contract`, then `eos`. The operation ends. A joiner that the user approved while it was offline collects its Membership this way, from any member that holds it.
3. Otherwise, the join request of the caller, a [`mod.user.signed_join_request`](../types/mod.user.signed_join_request.md).
4. While SwarmState lacks the caller's signature on a proposal, that proposal, a `mod.user.signed_contract_proposal`: the Membership first, then one for each power of the request, in the order of its `Powers`. The caller replies to each with one [`mod.crypto.signature`](../types/mod.crypto.signature.md): its signature on the contract of the proposal. The operation adds the signature to SwarmState as a `mod.user.contract_signature`, which SwarmState admits only when the signature verifies against the contract.
5. Each answer to the request, as SwarmState receives it: a `mod.user.signed_approval`, a `mod.user.signed_decline`, or a `mod.user.contract_signature` on a proposal, the caller's included. An answer does not end the join.
6. The caller's Membership, a `mod.auth.signed_contract` that names the request as `RequestID` and the caller as `Subject`, then `eos`. The management contracts reach the caller through SwarmState, once it follows its peers.

The join request names the caller as `Joiner` and this node as `Carrier`, asks for `powers`, sorted with `manage_swarm` first, and has a `Timeout` 1 hour after its `FiledAt`. This node signs it. Each proposal is a contract from the swarm's user to the caller that expires 365 days after the request's `FiledAt`. The Membership carries the permit [`mod.user.member_action`](../types/mod.user.member_action.md) alone and names the request as `RequestID`. A management contract carries the one permit of its power, [`mod.user.manage_swarm_action`](../types/mod.user.manage_swarm_action.md) or [`mod.user.manage_user_data_action`](../types/mod.user.manage_user_data_action.md), and names the request as `RequestID` too. This node proposes them.

[user, Joins](../README.md#joins) draws the join as a diagram, this operation included.

This node reuses the open join request it filed for the caller with the same `powers`, in any order, and its proposals, and files new ones otherwise. A request is open until its `Timeout` passes or SwarmState holds its result. A caller that calls again, after a restart of either node or a dropped connection, re-attaches to the same request. A new request needs room under two caps on the open requests this node carries: 4 for one caller, and 64 in all.

The wait ends when the caller disconnects, or when the request's `Timeout` passes. A decline does not end it. This node checks no power: the user's answer decides what the caller receives.

## Arguments

* powers (string8) – The powers the caller asks for besides its Membership, as a comma list of words: `manage_swarm` and `manage_user_data`. Empty (the default) asks for the Membership alone.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller holds no link to this node.
* An `error_message` reading `invalid powers: want manage_swarm or manage_user_data, each once` if `powers` names a word that is not a power, or a power twice.
* An `error_message` reading `no active contract` if this node has no active contract.
* An `error_message` reading `identity expelled from swarm` if the user has expelled the caller.
* An `error_message` reading `caller is already a swarm member` if the caller is a member of the swarm and SwarmState holds no membership of it in force.
* An `error_message` reading `too many open join requests` if a new request would pass a cap.
* An `error_message` reading `request expired` if the request's `Timeout` passes before SwarmState holds the caller's Membership.
* An `error_message` if the request or a proposal cannot be filed, or the caller's signature cannot be added.
* The objects listed above, ended by an `eos` object.

## Examples

A node whose Membership is in force already asks a member of its swarm for it:

```shellsession
$ astral-query 03b1...:user.carry_join -powers manage_user_data -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
{"Type":"mod.auth.signed_contract","Object":{...}}
{"Type":"eos","Object":""}
```
