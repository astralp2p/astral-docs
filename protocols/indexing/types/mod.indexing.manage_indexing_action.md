# mod.indexing.manage_indexing_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to enable indexing of a repository and to unregister another identity's indexer. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`indexing.enable_repo`](../ops/indexing.enable_repo.md) submits it, and [`indexing.unregister_indexer`](../ops/indexing.unregister_indexer.md) submits it when the caller does not own the registration.

The action is allowed for the node's user and the node. No role backs it. Any other identity is refused unless an external authority allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Repo (string8) – The repository the operation names; empty for [`indexing.unregister_indexer`](../ops/indexing.unregister_indexer.md), which names an indexer.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Repo`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.indexing.manage_indexing_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Repo": "local"
  }
}
```
