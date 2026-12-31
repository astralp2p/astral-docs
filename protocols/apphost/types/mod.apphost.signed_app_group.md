# mod.apphost.signed_app_group

A [`mod.apphost.app_group`](mod.apphost.app_group.md) body paired with the signature of the creator's
host. It is the stored and propagated form of an app group, a SwarmState entry. Its entry ID is the ID of
the group: the `GroupID` of a
[`mod.apphost.app_group_join_request`](mod.apphost.app_group_join_request.md) and the constraint of a
[`mod.apphost.app_group_member_role`](mod.apphost.app_group_member_role.md) clause.

It is a record and not a request: nothing answers it, and
[`user.swarm_requests`](../../user/ops/user.swarm_requests.md) does not list it. SwarmState admits it by
the rules of [`mod.apphost.app_group`](mod.apphost.app_group.md#admission).

## Fields

* AppGroup ([mod.apphost.app_group](mod.apphost.app_group.md)) – The embedded unsigned body.
* HostSig ([mod.crypto.signature](../../user/types/mod.crypto.signature.md)) – Signature produced with Host's private key over the body.

## Example

```json
{
  "Type": "mod.apphost.signed_app_group",
  "Object": {
    "AppGroup": {
      "Host": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
      "CreatedBy": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
      "CreatedAt": "2026-12-31T10:00:00Z",
      "Name": "Home wiki",
      "Purpose": "wiki"
    },
    "HostSig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
