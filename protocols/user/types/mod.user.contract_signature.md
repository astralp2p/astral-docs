# mod.user.contract_signature

One party's signature on the contract of a stored proposal. Sig is the signature
that [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md)
carries as `IssuerSig` or `SubjectSig`: Signer signs the proposal's
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md), so Sig verifies
against the contract body alone, and the entry has no signature of its own.

SwarmState admits a signature once it holds the proposal
([`mod.user.signed_contract_proposal`](mod.user.signed_contract_proposal.md)),
Signer is the issuer or the subject of the proposal's contract, and Sig verifies
against that contract. A signature whose proposal the set does not hold yet
waits until the proposal arrives.

Once the set holds a signature of each party, a node assembles the contract: the
proposal's contract with the issuer's signature and the subject's. Of the
signatures a party has stored, the node takes the one with the lowest entry ID,
so every node that holds the same entries builds the same bytes and the same
contract ID. The assembled contract is then a result of the request it names
([`mod.user.request_status`](mod.user.request_status.md)).

[`user.carry_join`](../ops/user.carry_join.md) adds the joiner's signature, and
[`user.answer_request`](../ops/user.answer_request.md) adds the user's when it
approves a join request, and returns it. A carrier that holds ManageSwarm and
adopts the joiner with [`user.adopt`](../ops/user.adopt.md) adds its own, as
the issuer of the membership.

## Fields

* ProposalID (object_id) – Entry ID of the stored signed proposal.
* Signer (identity) – Identity that signs, the contract's issuer or its subject.
* Sig ([mod.crypto.signature](mod.crypto.signature.md)) – Signature of Signer over the contract body of the proposal.

## Example

```json
{
  "Type": "mod.user.contract_signature",
  "Object": {
    "ProposalID": "data1q9m3fd0d3x5kz7vu4tn2yjh8lcw6ar5p0se4gbxn8o2ty7k1hvnqe",
    "Signer": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Sig": {
      "Data": "MEQCIA1k0kZl0ZTd5KQv0pZL5kE2c8R5Mz0qY1g6kPq3rTfMAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
