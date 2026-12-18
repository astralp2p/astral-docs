# mod.user.signed_contract_proposal

A [`mod.user.contract_proposal`](mod.user.contract_proposal.md) body paired with
the proposer's signature. It is the stored and propagated form of a proposal, a
SwarmState entry. Its entry ID is the `ProposalID` that each
[`mod.user.contract_signature`](mod.user.contract_signature.md) names.

[`user.carry_join`](../ops/user.carry_join.md) files and sends it,
[`user.join`](../ops/user.join.md) signs the contract of the one it receives,
and [`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
streams it as an answer to a contract request.

## Fields

* ContractProposal ([mod.user.contract_proposal](mod.user.contract_proposal.md)) – The embedded unsigned proposal body.
* ProposedBySig ([mod.crypto.signature](mod.crypto.signature.md)) – Signature produced with ProposedBy's private key over the proposal body.

## Example

```json
{
  "Type": "mod.user.signed_contract_proposal",
  "Object": {
    "ContractProposal": {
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
    },
    "ProposedBySig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
