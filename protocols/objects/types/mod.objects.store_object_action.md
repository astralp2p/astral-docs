# mod.objects.store_object_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to create and store objects. It is a derived action, not a [grantable action](../../auth/README.md#kinds-of-type): it never appears in a clause, no contract carries it, and an app never requests it. [`objects.create`](../ops/objects.create.md) and [`objects.store`](../ops/objects.store.md) submit it, once, before they open a repository.

The action is allowed for the node's user and the node. No role backs it. Any other identity is refused unless an external authority allows it, an app the node hosts included: an app keeps its files in its own [VFS](../../vfs/README.md).

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Repo (string8) – The repository the operation names; empty when it names none, which selects the write-default repository.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Repo`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.objects.store_object_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Repo": "local"
  }
}
```
