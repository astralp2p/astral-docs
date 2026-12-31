# mod.apphost.signed_app_group_join_request

A [`mod.apphost.app_group_join_request`](mod.apphost.app_group_join_request.md) body paired with the
app's signature. It is the stored and propagated form of the request, a SwarmState entry. Its entry ID is
the `RequestID` that the answers and the contract name.

[`apphost.join_group`](../ops/apphost.join_group.md) files it, and
[`user.swarm_requests`](../../user/ops/user.swarm_requests.md) streams it with its status. SwarmState
admits it by the rules of
[`mod.apphost.app_group_join_request`](mod.apphost.app_group_join_request.md#admission).

## Fields

* AppGroupJoinRequest ([mod.apphost.app_group_join_request](mod.apphost.app_group_join_request.md)) – The embedded unsigned request body.
* FiledBySig ([mod.crypto.signature](../../user/types/mod.crypto.signature.md)) – Signature produced with FiledBy's private key over the request body.

## Example

```json
{
  "Type": "mod.apphost.signed_app_group_join_request",
  "Object": {
    "AppGroupJoinRequest": {
      "FiledBy": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
      "FiledAt": "2026-12-31T10:00:00Z",
      "Timeout": "2026-12-31T11:00:00Z",
      "GroupID": "data1..."
    },
    "FiledBySig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
