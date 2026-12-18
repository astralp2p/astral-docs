# mod.user.contract_proposal

The unsigned body of a contract that waits for its signatures. ProposedBy puts
Contract up for its issuer and its subject to sign. Wrap it in
[`mod.user.signed_contract_proposal`](mod.user.signed_contract_proposal.md)
before storing or propagating it.

Each party signs the contract body, not the proposal, and stores its signature
as a [`mod.user.contract_signature`](mod.user.contract_signature.md). A
proposal grants nothing: only the
[`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md)
assembled from it carries authority.

The contract's `RequestID` names the request the proposal answers. A proposal
has no Timeout of its own: the request has one, and a proposal that names no
request never expires on its own.

[`user.carry_join`](../ops/user.carry_join.md) files the proposal of a joiner's
membership, with the carrier as ProposedBy.

SwarmState admits a proposal once ProposedBy is a member of the swarm. The
contract must name an issuer and a subject and carry no nil clause.

## Fields

* Contract ([mod.auth.contract](../../auth/types/mod.auth.contract.md)) – The contract the proposal puts up for signing.
* ProposedBy (identity) – Identity of the member that proposes the contract and signs the proposal.

The signable text is one ASCII line of at most 154 bytes:

```
<proposed by> proposes contract <contract id>
```

`<contract id>` is the object ID of the contract, or `none` when the proposal
holds no contract.

## Example

```json
{
  "Type": "mod.user.contract_proposal",
  "Object": {
    "Contract": {
      "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
      "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
      "Clauses": [
        { "Type": "mod.user.swarm_member_role", "Constraints": null, "Delegation": 0 }
      ],
      "ExpiresAt": "2027-12-09T10:00:00Z",
      "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
    },
    "ProposedBy": "02c4b8d1e7a35f09126cb8e47d3a9f5e01b2c6d8a4f7e39b05c1d2a8e6f4b3c7d9"
  }
}
```
