# mod.apphost.signed_register_identity_request

A [`mod.apphost.register_identity_request`](mod.apphost.register_identity_request.md)
body paired with the host's signature. It is the stored and propagated form of
an app registration request, a SwarmState entry. Its entry ID is the `RequestID`
that the answers and the host's hosting contract to the app name.

[`apphost.register`](../ops/apphost.register.md) files it, and
[`user.swarm_requests`](../../user/ops/user.swarm_requests.md) streams it with its
status.

## Fields

* RegisterIdentityRequest ([mod.apphost.register_identity_request](mod.apphost.register_identity_request.md)) – The embedded unsigned request body.
* FiledBySig ([mod.crypto.signature](../../user/types/mod.crypto.signature.md)) – Signature produced with FiledBy's private key over the request body.

## Example

```json
{
  "Type": "mod.apphost.signed_register_identity_request",
  "Object": {
    "RegisterIdentityRequest": {
      "FiledBy": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
      "Name": "notes",
      "Origin": "https://notes.example",
      "RegistrantHash": "XvSuBgVxxq1dvwdDvJ7iTiiyu8WmxJcrS513p7hhuyo=",
      "RequestsVFS": true,
      "RequestsEvaluator": false,
      "Attachments": null,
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
