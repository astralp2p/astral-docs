# mod.user.signed_expulsion

A [`mod.user.expulsion`](mod.user.expulsion.md) body paired with the issuer's signature. `mod.user.signed_expulsion` is the wire, stored, and propagated form of a swarm ban, a SwarmState entry.

[`user.expel`](../ops/user.expel.md) returns it. A node that stores it pushes it once to each node it voids that the node was linked with: the expelled node, and each node the expelled node admitted that no longer counts as a member ([user](../README.md)). A voided node accepts only an expulsion that its user issued and that names it or the issuer of its active contract.

## Fields

* Expulsion ([mod.user.expulsion](mod.user.expulsion.md)) – The embedded unsigned expulsion body.
* IssuerSig ([mod.crypto.signature](mod.crypto.signature.md)) – Signature produced with the issuer's private key over the expulsion body.

## Example

```json
{
  "Type": "mod.user.signed_expulsion",
  "Object": {
    "Expulsion": {
      "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
      "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
      "ExpelledAt": "2026-12-09T10:00:00Z",
      "RequestID": null
    },
    "IssuerSig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
