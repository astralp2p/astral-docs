# mod.tree.read_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
get and list config tree nodes. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`tree.get`](../ops/tree.get.md) and [`tree.list`](../ops/tree.list.md) submit it,
once, before they walk the path.

The action is allowed for the node's user, the node, and a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role. It ignores `Path`: a
holder reads every path. Any other identity is refused unless the external authority allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Path (string16) – The path the operation names, as the caller wrote it.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Path`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.tree.read_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Path": "/mod/tcp/settings/listen"
  }
}
```
