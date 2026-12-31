# mod.apphost.manage_handler_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
bind or remove the handlers of other identities. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`apphost.bind`](../ops/apphost.bind.md) asks it once, when a session binds, for the session's
authenticated identity. A holder removes handlers by token whatever owner they record; every
other session removes only the handlers it registered.

It is allowed for the node's user and for the node, and for the node's
[manager](../../sys/README.md#manager) when the query originates on this node. No other identity
holds it, and a query over a link or from an MCP agent does not pass the manager.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.apphost.manage_handler_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
