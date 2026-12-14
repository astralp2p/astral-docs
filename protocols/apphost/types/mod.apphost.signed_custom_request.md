# mod.apphost.signed_custom_request

A [`mod.apphost.custom_request`](mod.apphost.custom_request.md) body paired with
the host's signature. It is the stored and propagated form of an app request, a
SwarmState entry. Its entry ID is the `RequestID` that the answers and the
host's [`mod.apphost.custom_request_result`](mod.apphost.custom_request_result.md)
name.

[`apphost.request_approval`](../ops/apphost.request_approval.md) files it, and
[`user.swarm_requests`](../../user/ops/user.swarm_requests.md) streams it with its
status.

## Fields

* CustomRequest ([mod.apphost.custom_request](mod.apphost.custom_request.md)) – The embedded unsigned request body.
* FiledBySig ([mod.crypto.signature](../../user/types/mod.crypto.signature.md)) – Signature produced with FiledBy's private key over the request body.

## Example

```json
{
  "Type": "mod.apphost.signed_custom_request",
  "Object": {
    "CustomRequest": {
      "FiledBy": "031b84c5567b126440995d3ed5aaba0565d71e1834604819ff9c17f5e9d5dd078f",
      "App": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
      "Approver": "manage_swarm",
      "DisplayText": "Let notes share the shopping list with the family?",
      "Payload": "AAECAwQFBgcICQoLDA0ODw==",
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
