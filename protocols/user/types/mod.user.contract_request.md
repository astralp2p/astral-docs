# mod.user.contract_request

The unsigned body of a request for clauses for an identity, for example an app
that the filing node hosts. FiledBy signs it. Wrap it in
[`mod.user.signed_contract_request`](mod.user.signed_contract_request.md)
before storing or propagating it.

[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
files it for an app the node hosts. SwarmState admits it once FiledBy is a
member of the swarm.

A contract that names the request as its `RequestID` and has Identity as its
`Subject` fulfils the request
([`mod.user.request_status`](mod.user.request_status.md)). The parties of that
contract sign it through a
[`mod.user.signed_contract_proposal`](mod.user.signed_contract_proposal.md) and
their [`mod.user.contract_signature`](mod.user.contract_signature.md) entries.

A contract carries the request out when it has at least one clause and each of
its clauses encodes byte-equal, Type, Constraints and Delegation alike, to one
of the requested clauses. A contract that copies the clauses always qualifies. Who
issues the contract is checked separately.

A request is answered with an approval or a decline. The answer action
[`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md)
names who may approve it. [`user.answer_request`](../ops/user.answer_request.md)
approves it. A node approves a contract request on its own only while
[`contract_auto_approve`](../../../topics/node-policies.md#the-contract-switch) is on in
its configuration. The setting is off by default.

## Fields

* FiledBy (identity) – Identity of the node that files the request and signs it.
* Identity (identity) – Identity the requested clauses are for.
* Permits ([[]mod.auth.clause](../../auth/types/mod.auth.clause.md)) – The clauses requested. Each names an action ([auth, Kinds of type](../../auth/README.md#kinds-of-type)); a role is refused. A clause is approved only when the approver roots it ([auth, Chain roots](../../auth/README.md#chain-roots)). The field keeps its name `Permits`.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It
  is after FiledAt and at most 1 hour after it; a new request defaults to
  exactly 1 hour after FiledAt.

The signable text is one ASCII line:

```
<filed by> requests permits (<n>) for <identity> until <YYYY-MM-DD hh:mm:ss>
```

`<n>` is the number of clauses in Permits. The time is Timeout in UTC, to the second; a
fraction of a second is dropped.

## Example

```json
{
  "Type": "mod.user.contract_request",
  "Object": {
    "FiledBy": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Identity": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Permits": [
      { "Type": "mod.objects.read_object_action", "Constraints": null, "Delegation": 0 }
    ],
    "FiledAt": "2026-12-09T10:00:00Z",
    "Timeout": "2026-12-09T11:00:00Z"
  }
}
```
