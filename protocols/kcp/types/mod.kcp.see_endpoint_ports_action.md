# mod.kcp.see_endpoint_ports_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
list the endpoint port mappings of the node. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`kcp.list_endpoint_local_mappings`](../ops/kcp.list_endpoint_local_mappings.md) submits it, once, for its caller.

The action is allowed for the node's user, the node, and a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role. No other identity holds it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.kcp.see_endpoint_ports_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
