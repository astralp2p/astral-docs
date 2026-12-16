# mod.apphost.signed_app_request

A [`mod.apphost.app_request`](mod.apphost.app_request.md) body paired with the
app's signature. It is the stored and propagated form of an app request, a
SwarmState entry. Its entry ID is the `RequestID` that the answers name.

[`apphost.raise_app_request`](../ops/apphost.raise_app_request.md) files it, and
[`user.swarm_requests`](../../user/ops/user.swarm_requests.md) streams it with its
status. SwarmState admits it by the rules of
[`mod.apphost.app_request`](mod.apphost.app_request.md#admission).

## Fields

* AppRequest ([mod.apphost.app_request](mod.apphost.app_request.md)) – The embedded unsigned request body.
* FiledBySig ([mod.crypto.signature](../../user/types/mod.crypto.signature.md)) – Signature produced with FiledBy's private key over the request body.

## Example

```json
{
  "Type": "mod.apphost.signed_app_request",
  "Object": {
    "AppRequest": {
      "FiledBy": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
      "FiledAt": "2026-12-16T10:00:00Z",
      "Timeout": "2026-12-16T11:00:00Z",
      "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
      "Intent": "share-list"
    },
    "FiledBySig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
