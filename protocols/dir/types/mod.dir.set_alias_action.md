# mod.dir.set_alias_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
set an alias, and remove one. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).
[`dir.set_alias`](../ops/dir.set_alias.md) submits it, once, before it writes an alias.

The action is allowed for the node's user, the node, and the node's
[manager](../../sys/README.md#manager). A node that holds the swarm manager role is not allowed: it may read the
alias map, but setting an alias changes the node. Any other identity is refused unless the external authority
allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.dir.set_alias_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
