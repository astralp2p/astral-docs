# mod.user.join_request

The unsigned body of a request for Joiner to join the swarm. Carrier,
the member the joiner reached, files it and signs it as its only signer. The
joiner consents by signing its membership as subject, not by signing the
request. Wrap it in
[`mod.user.signed_join_request`](mod.user.signed_join_request.md) before storing
or propagating it.

[`user.carry_join`](../ops/user.carry_join.md) files it for the node that calls
it, and the user answers it with
[`user.answer_request`](../ops/user.answer_request.md). The user's yes is the
user key's signature on the membership of the proposal that Carrier filed with
the request ([`mod.user.signed_contract_proposal`](mod.user.signed_contract_proposal.md)).
A join request has no [`mod.user.approval`](mod.user.approval.md). The
[`mod.user.approve_join_action`](mod.user.approve_join_action.md) names who may
answer it. Carrier signs no Membership, except as its issuer when Carrier holds
[ManageSwarm](mod.user.manage_swarm_action.md) and a
[`user.adopt`](../ops/user.adopt.md) on Carrier by Carrier itself or its
manager started the join: Carrier then signs the Membership with its node key,
and the request needs no answer. Otherwise the answer decides whether the
joiner receives one.

The membership fulfils the request
([`mod.user.request_status`](mod.user.request_status.md)). It is a
[`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) from
the user, or from Carrier when Carrier issues it, to Joiner. It carries the
member permit alone, names the entry ID of the signed request as its
`RequestID`, and expires 365 days after FiledAt, and no later than Carrier's
own Membership and ManageSwarm contract when Carrier issues it. A
[`mod.user.decline`](mod.user.decline.md) of the request does not end it.

SwarmState admits a join request once Carrier is a member of the swarm. It rejects a join request whose Carrier is its Joiner, for good: a node never carries its own join.

## Fields

* Joiner (identity) – Identity of the node that asks to join.
* Carrier (identity) – Identity of the member that carries the request in and signs it.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It
  is after FiledAt and at most 1 hour after it; a new request defaults to
  exactly 1 hour after FiledAt.

The signable text is one ASCII line of at most 175 bytes:

```
<carrier> carries <joiner> to join until <YYYY-MM-DD hh:mm:ss>
```

The time is Timeout in UTC, to the second; a fraction of a
second is dropped.

## Example

```json
{
  "Type": "mod.user.join_request",
  "Object": {
    "Joiner": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Carrier": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "FiledAt": "2026-12-09T10:00:00Z",
    "Timeout": "2026-12-09T11:00:00Z"
  }
}
```
