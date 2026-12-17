# mod.objects.register_blueprint_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to register a blueprint. It is a derived action, not a [grantable action](../../auth/README.md#kinds-of-type): it never appears in a clause, no contract carries it, and an app never requests it. [`objects.register_blueprint`](../ops/objects.register_blueprint.md) submits it, once.

The action is allowed for the node's user, the node and a holder of the [hosted identity](../../apphost/types/mod.apphost.hosted_identity_role.md) role: an app the node hosts, through its hosting contract, and every swarm member. A clause never names it, so a contract grants it to nobody.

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
