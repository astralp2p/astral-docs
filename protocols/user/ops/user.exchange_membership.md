# user.exchange_membership

Exchange two members' Memberships. The caller sends its own Membership, this node adds it to SwarmState, authorizes the caller, and answers this node's Membership, its active contract. [`user.introduce`](user.introduce.md) calls this operation on the node it introduces this node to, so the two nodes hold each other's Membership before either follows the other ([user, Synchronisation](../README.md#synchronisation)).

A node serves its SwarmState only to a member whose Membership it holds, and two members that no member links hold none of each other's. Each would refuse the other's follow. The exchange gives each node the other's Membership, which each admits through its SwarmState as it admits every entry, by its signatures and its anchor ([user, Admission](../README.md#admission)). The caller's Membership is part of a query the caller makes and this node answers, and no push.

Right after a start, the operation answers once this node has loaded its SwarmState and its active contract: it waits for both before it reads the caller's Membership.

The caller sends its own Membership, a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md), as the first object of the query, within 5 seconds of the query. When that contract is a Membership whose subject is the caller, this node adds it to SwarmState as it adds every entry. This node ignores any other contract, so the exchange carries no other contract into the set. A Membership the set does not admit, such as one of another user, is not stored.

Then the caller must hold [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md), which every member holds by its Membership alone. A caller whose Membership the set did not admit is refused, unless it holds the action in another way. This node answers its own Membership only to a caller it authorizes.

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – One `mod.auth.signed_contract`: the caller's Membership.

## Returned objects

The operation returns one of:
* An `error_message` if the first object is not a `mod.auth.signed_contract`.
* An `error_message` if the caller sends no Membership within 5 seconds of the query.
* An `error_message` reading `not permitted` if the caller is not authorized.
* This node's Membership, its active contract, a `mod.auth.signed_contract`.

## Examples

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.signed_contract","Object":{...}}' | astral-query user.exchange_membership -in json -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```
