# mod.tcp.manage_listener_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
open and close ephemeral TCP listeners. It is a derived action, not a [grantable action](../../auth/README.md#kinds-of-type): no contract carries it, and a clause that names it is refused when a contract is validated and when it is indexed. An app never requests it.

[`tcp.new_ephemeral_listener`](../ops/tcp.new_ephemeral_listener.md) and [`tcp.close_ephemeral_listener`](../ops/tcp.close_ephemeral_listener.md) submit it, once, for their caller.

The action is allowed for the node's user and for the node. A swarm manager does not hold it,
and no other identity holds it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.tcp.manage_listener_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
