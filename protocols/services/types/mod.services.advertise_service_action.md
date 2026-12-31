# mod.services.advertise_service_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
advertise itself as a provider of one service. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`services.advertise`](../ops/services.advertise.md) asks it once for each name of the binding,
for the caller. The node asks it again for each name of a binding after the caller's
authority changes ([Admission](../ops/services.advertise.md#admission)).

It is allowed for the node's user, and for an identity that holds the
[hosted identity](../../apphost/types/mod.apphost.hosted_identity_role.md) role: the node, a swarm
member, and an identity a host issued a hosting contract. The operation refuses the node
identity before it asks, so an app this node hosts advertises and the node does not.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Service (string8) – The service name the actor advertises.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Service`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.services.advertise_service_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Service": "player"
  }
}
```
