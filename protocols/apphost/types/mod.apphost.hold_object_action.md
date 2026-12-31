# mod.apphost.hold_object_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
pin an object against removal. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`apphost.hold_object`](../ops/apphost.hold_object.md) asks it for the caller before it places a
hold, once for a single `id` and once for a batch.

It is allowed for the node's user and for the node. No other identity holds it, an app this node
hosts included: no role backs the action and no clause names it. An app keeps its files in its
own [VFS](../../vfs/README.md) and holds no raw object.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* ObjectID (object_id) – The object to hold. Nil in batch mode, because the object IDs arrive after the decision.

In JSON the embedded check's fields appear directly in the `Object` value, beside `ObjectID`, not
under a `Check` key. A nil `ObjectID` is `null`.

## Example

```json
{
  "Type": "mod.apphost.hold_object_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "ObjectID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
