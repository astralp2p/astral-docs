# mod.objects.register_blueprint_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to register a blueprint. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`objects.register_blueprint`](../ops/objects.register_blueprint.md) submits it, once.

The action is allowed for the node's user, the node and a holder of the [hosted identity](../../apphost/types/mod.apphost.hosted_identity_role.md) role: an app the node hosts, through its hosting contract, and every swarm member.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check` key.

## Example

```json
{
  "Type": "mod.objects.register_blueprint_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
