# mod.indexing.register_indexer_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to register an indexer and to subscribe to it. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`indexing.register_indexer`](../ops/indexing.register_indexer.md) and [`indexing.subscribe`](../ops/indexing.subscribe.md) submit it, once.

The action is allowed for the node's user, the node and a holder of the [hosted identity](../../apphost/types/mod.apphost.hosted_identity_role.md) role; a local caller holds it as an app the node hosts, through its hosting contract. Any other identity is refused unless an external authority allows it. [`indexing.register_indexer`](../ops/indexing.register_indexer.md) refuses the node as a caller, so in practice the user and the apps the node hosts register.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check` key.

## Example

```json
{
  "Type": "mod.indexing.register_indexer_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
