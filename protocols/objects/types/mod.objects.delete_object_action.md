# mod.objects.delete_object_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to delete an object and to purge a repository. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`objects.delete`](../ops/objects.delete.md) and [`objects.purge`](../ops/objects.purge.md) submit it, once, before they look up the repository.

The action is allowed for the node's user and the node. No role backs it. Any other identity is refused unless an external authority allows it. Writing and deleting are separate: [`mod.objects.store_object_action`](mod.objects.store_object_action.md) does not imply it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* ObjectID (object_id) – The object the operation names; nil for [`objects.purge`](../ops/objects.purge.md), which names a repository alone.
* Repo (string8) – The repository the operation names.

In JSON the embedded check's fields appear directly in the `Object` value, beside `ObjectID` and `Repo`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.objects.delete_object_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "ObjectID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp",
    "Repo": "local"
  }
}
```
