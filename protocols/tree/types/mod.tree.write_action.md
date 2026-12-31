# mod.tree.write_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
set and delete config tree nodes. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`tree.set`](../ops/tree.set.md) and [`tree.delete`](../ops/tree.delete.md)
submit it, once, before they read any input or look up a node.

The action is allowed for the node's user, the node, and the node's
[manager](../../sys/README.md#manager). A node that holds the swarm manager role is not allowed: it may read the tree,
but writing it changes the node. The action ignores `Path`: a holder writes every path. Any other
identity is refused unless the external authority allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Path (string16) – The path the operation names, as the caller wrote it.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Path`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.tree.write_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Path": "/mod/tcp/settings/listen"
  }
}
```
