# mod.user.contract_request

The unsigned body of a request for permits for an identity, for example an app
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

A contract carries the request out when it has at least one permit and each of
its permits encodes byte-equal, Action, Constraints and Delegation alike, to one
of the requested Permits. A contract that copies Permits always qualifies. Who
issues the contract is checked separately.

A request is answered with an approval or a decline. The answer action
[`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md)
names who may approve it. [`user.answer_request`](../ops/user.answer_request.md)
approves it, and a node that holds
[ManageSwarm](mod.user.manage_swarm_action.md) approves a request of a filer
that holds ManageSwarm on its own.

## Fields

* FiledBy (identity) – Identity of the node that files the request and signs it.
* Identity (identity) – Identity the requested permits are for.
* Permits ([[]mod.auth.permit](../../auth/types/mod.auth.permit.md)) – The permits requested.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It
  is after FiledAt and at most 1 hour after it; a new request defaults to
  exactly 1 hour after FiledAt.

The signable text is one ASCII line:

```
<filed by> requests permits (<n>) for <identity> until <YYYY-MM-DD hh:mm:ss>
```

`<n>` is the number of Permits. The time is Timeout in UTC, to the second; a
fraction of a second is dropped.

## Example

```json
{
  "Type": "mod.user.contract_request",
  "Object": {
    "FiledBy": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Identity": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Permits": [
      { "Action": "mod.auth.serve_apps_action", "Constraints": null, "Delegation": 0 }
    ],
    "FiledAt": "2026-12-09T10:00:00Z",
    "Timeout": "2026-12-09T11:00:00Z"
  }
}
```
