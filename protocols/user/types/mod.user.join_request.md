# mod.user.join_request

The unsigned body of a request for Joiner to join the swarm, with the powers it
asks for. Carrier,
the member the joiner reached, files it and signs it as its only signer. The
joiner consents by signing its membership as subject, not by signing the
request. Wrap it in
[`mod.user.signed_join_request`](mod.user.signed_join_request.md) before storing
or propagating it.

[`user.carry_join`](../ops/user.carry_join.md) files it for the node that calls
it, and the user answers it with
[`user.answer_request`](../ops/user.answer_request.md). The yes is the
issuer's signature on the membership of the proposal that Carrier filed with
the request ([`mod.user.signed_contract_proposal`](mod.user.signed_contract_proposal.md)).
A join request has no [`mod.user.approval`](mod.user.approval.md). The
[`mod.user.adopt_node_action`](mod.user.adopt_node_action.md) for the joiner and the roles of
Powers allows the user, and a holder of the
[swarm manager](mod.user.swarm_manager_role.md) role when Powers names no `manage_swarm`, to
answer it. Carrier checks no power of the joiner: the issuer's answer decides what the joiner
receives. Carrier names itself as the issuer of the proposal when it holds the swarm manager role
and Powers is empty or `manage_user_data`, and the user otherwise; a request for `manage_swarm`
has the user as issuer, since only the user makes a manager.

The answer is the issuer's signature on the Membership of Joiner. The
Membership fulfils the request
([`mod.user.request_status`](mod.user.request_status.md)). It is a
[`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) from
the user, or from Carrier, to Joiner. It carries the clause
[`mod.user.swarm_member_role`](mod.user.swarm_member_role.md) and, for Powers, the clause of
its highest role: `manage_swarm` names
[`mod.user.swarm_manager_role`](mod.user.swarm_manager_role.md) and `manage_user_data` names
[`mod.user.swarm_trusted_member_role`](mod.user.swarm_trusted_member_role.md). Each clause has
`Delegation` 0 and no constraints. It names the entry ID of the signed request as its `RequestID`, and expires 365
days after FiledAt. The Membership is the request's result. A
[`mod.user.decline`](mod.user.decline.md) of the request does not end it.

SwarmState admits a join request once Carrier is a member of the swarm. It rejects a join request whose Carrier is its Joiner, for good: a node never carries its own join.

## Fields

* Joiner (identity) – Identity of the node that asks to join.
* Carrier (identity) – Identity of the member that carries the request in and signs it.
* Powers ([string8](../../../primitive-types/string8.md)) – The powers the joiner asks for besides the swarm member role, as one comma list in its canonical form: the words `manage_swarm` and `manage_user_data`, sorted, each at most once, with no space, for example `manage_swarm,manage_user_data`. Empty when the joiner asks for its Membership alone.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It
  is after FiledAt and at most 1 hour after it; a new request defaults to
  exactly 1 hour after FiledAt.

The signable text is one ASCII line of at most 210 bytes:

```
<carrier> carries <joiner> to join with <powers> until <YYYY-MM-DD hh:mm:ss>
```

`<powers>` is Powers as it stands. When Powers is empty, the
text omits ` with <powers>` and is at most 175 bytes. The time is Timeout in
UTC, to the second; a fraction of a second is dropped.

A request whose Powers is not in its canonical form, that is, names a word
that is not a power, names a power twice, or lists the words out of order or
with a space, shows ` with invalid powers` in place of the list, so that no word of
its own can lengthen the text. SwarmState rejects such a request.

## Example

```json
{
  "Type": "mod.user.join_request",
  "Object": {
    "Joiner": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Carrier": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Powers": "manage_user_data",
    "FiledAt": "2026-12-09T10:00:00Z",
    "Timeout": "2026-12-09T11:00:00Z"
  }
}
```
