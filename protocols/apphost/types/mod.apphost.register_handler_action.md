# mod.apphost.register_handler_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
register a handler for the queries addressed to the actor itself. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`apphost.register_handler`](../ops/apphost.register_handler.md) asks it for the caller. The
apphost WebSocket flow asks it for the identity a session registers a service for
([WebSocket transport](../../../topics/ws-transport.md)). Both refuse the node identity before
they ask.

It is allowed for the node's user, and for an identity that holds the
[hosted identity](mod.apphost.hosted_identity_role.md) role: the node, a swarm member, and an
identity a host issued a hosting contract. So an app this node hosts registers a handler for
itself, and a guest that holds no hosting contract does not.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.apphost.register_handler_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
