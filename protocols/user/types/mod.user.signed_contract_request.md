# mod.user.signed_contract_request

A [`mod.user.contract_request`](mod.user.contract_request.md) body paired with
the filer's signature. It is the stored and propagated form of a contract
request, a SwarmState entry. Its entry ID is the `RequestID` that answers,
proposals and contracts name.

[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
files it, and [`user.swarm_requests`](../ops/user.swarm_requests.md) streams it
with its status.

## Fields

* ContractRequest ([mod.user.contract_request](mod.user.contract_request.md)) – The embedded unsigned request body.
* FiledBySig ([mod.crypto.signature](mod.crypto.signature.md)) – Signature produced with FiledBy's private key over the request body.

## Example

```json
{
  "Type": "mod.user.signed_contract_request",
  "Object": {
    "ContractRequest": {
      "FiledBy": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
      "Identity": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
      "Permits": [
        { "Type": "mod.objects.read_object_action", "Constraints": null, "Delegation": 0 }
      ],
      "FiledAt": "2026-12-09T10:00:00Z",
      "Timeout": "2026-12-09T11:00:00Z"
    },
    "FiledBySig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
