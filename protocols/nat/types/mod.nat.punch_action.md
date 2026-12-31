# mod.nat.punch_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
make this node punch a hole to a peer and consume it as the initiator. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`nat.punch`](../ops/nat.punch.md) submits it, once, for its caller. [`nat.node_consume_hole`](../ops/nat.node_consume_hole.md) submits it for its caller when it runs with `identity`.

The action is allowed for the node's user and for the node. A swarm manager does not hold it,
and no other identity holds it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.nat.punch_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
