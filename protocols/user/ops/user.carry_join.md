# user.carry_join

Carry the join of the calling node into this node's swarm with `powers`. The caller is a node without an active contract that runs [`user.join`](user.join.md); this node is its carrier. The operation files the join request and a proposal of the caller's Membership with the roles of `powers` in SwarmState, asks the caller to sign the proposal, and keeps the caller connected until SwarmState holds the Membership with both signatures: the caller's and its issuer's. The issuer answers with [`user.answer_request`](user.answer_request.md): the user, or this node when it issued the proposal. This node signs no contract of its own accord.

The operation sends these objects, in order:

1. When a manager node issued this node's membership, the Membership of that issuer from the user, a `mod.auth.signed_contract` that carries the [`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md) clause. A node sends none otherwise. The operation answers `no active contract` when this node holds no such Membership of the issuer.
2. This node's own membership, a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md). The caller reads the user of the swarm from its issuer, or from the issuer of the Membership sent before it when two are sent, and checks that the issuer of this node's membership is the subject of that Membership.
3. When SwarmState holds a Membership of the caller that is in force, the caller's Membership, a `mod.auth.signed_contract`, then `eos`. The operation ends. A joiner that its issuer approved while it was offline collects its Membership this way, from any member that holds it. The caller accepts a Membership that the user or this node issued, so a Membership that a manager node issued is collected from that node.
4. Otherwise, the join request of the caller, a [`mod.user.signed_join_request`](../types/mod.user.signed_join_request.md).
5. While SwarmState lacks the caller's signature on the proposal, the proposal, a `mod.user.signed_contract_proposal` of the Membership. The caller replies with one [`mod.crypto.signature`](../types/mod.crypto.signature.md): its signature on the contract of the proposal. The operation adds the signature to SwarmState as a `mod.user.contract_signature`, which SwarmState admits only when the signature verifies against the contract.
6. Each answer to the request, as SwarmState receives it: a `mod.user.signed_approval`, a `mod.user.signed_decline`, or a `mod.user.contract_signature` on a proposal, the caller's included. An answer does not end the join.
7. The caller's Membership, a `mod.auth.signed_contract` that names the request as `RequestID` and the caller as `Subject`, then `eos`.

The join request names the caller as `Joiner` and this node as `Carrier`, asks for `powers`, as the sorted canonical comma list, and has a `Timeout` 1 hour after its `FiledAt`. This node signs it. The proposal is a contract to the caller that expires 365 days after the request's `FiledAt`. Its issuer is this node when this node holds the [swarm manager](../types/mod.user.swarm_manager_role.md) role and `powers` is empty or `manage_user_data`, and the swarm's user otherwise. A request for `manage_swarm` has the user as issuer, since only the user makes a manager. The Membership carries the clause [`mod.user.swarm_member_role`](../types/mod.user.swarm_member_role.md) and, for `powers`, the clause of the highest role: `manage_swarm` names [`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md) and `manage_user_data` names [`mod.user.swarm_trusted_member_role`](../types/mod.user.swarm_trusted_member_role.md). Each clause has `Delegation` 0 and no constraints. The Membership names the request as `RequestID`. This node proposes it.

[user, Joins](../README.md#joins) draws the join as a diagram, this operation included.

This node reuses the open join request it filed for the caller with the same `powers`, in any order, and its proposals, and files new ones otherwise. A request is open until its `Timeout` passes or SwarmState holds its result. A caller that calls again, after a restart of either node or a dropped connection, re-attaches to the same request. A new request needs room under two caps on the open requests this node carries: 4 for one caller, and 64 in all.

The wait ends when the caller disconnects, or when the request's `Timeout` passes. A decline does not end it. This node checks no power of the caller: the issuer's answer decides what the caller receives.

## Authorization

Asks [`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md)`{}` for this node, not the caller, when `powers` is empty or `manage_user_data`, before it picks the issuer of the proposal: this node when a row passes, the swarm's user otherwise. A refusal refuses nothing: the user issues the proposal. The caller is asked no action: the link and the issuer's answer decide. A caller that holds no link to this node is answered `not permitted` before anything else.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

## Arguments

* powers (string8) – The powers the caller asks for besides its Membership, as a comma list of words: `manage_swarm` and `manage_user_data`. Empty (the default) asks for the Membership alone.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller holds no link to this node.
* An `error_message` reading `"<word>" is not a power` or `power "<word>" named twice` if `powers` names a word that is not a power, or a power twice.
* An `error_message` reading `no active contract` if this node has no active contract.
* An `error_message` reading `identity expelled from swarm` if the user has expelled the caller.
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
