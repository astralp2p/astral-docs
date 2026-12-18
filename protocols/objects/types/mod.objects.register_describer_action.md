# mod.objects.register_describer_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to register a describer. It is a derived action, not a [grantable action](../../auth/README.md#kinds-of-type): it never appears in a clause, no contract carries it, and an app never requests it. [`objects.register_describer`](../ops/objects.register_describer.md) submits it, once, for the caller.

The action is allowed for the node's user, the node and a holder of the [hosted identity](../../apphost/types/mod.apphost.hosted_identity_role.md) role; a local caller holds it as an app the node hosts, through its hosting contract. A clause never names it, so a contract grants it to nobody. Any other identity is refused unless an external authority allows it. [`objects.register_describer`](../ops/objects.register_describer.md) refuses the node as a caller, so in practice the user and the apps the node hosts register.

The node asks the action about the provider as well. When it routes an [`objects.describe`](../ops/objects.describe.md) call to an external describer it asks the action for the describer as the actor, and removes the describer when the answer is no. A registration therefore never outlives the right to register.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check` key.

## Example

```json
{
  "Type": "mod.objects.register_describer_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
