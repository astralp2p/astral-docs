# mod.messaging.receive_message_action

Permission for `ActorID`, the recipient, to receive from `FromID`. The
recipient's node checks it after delivery provenance and hosting, before
reading the message. Denial answers the delivery with an `error_message`
reading `not admitted`.

Send and receive permissions are separate. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).
No authorizer of a module answers it: only the external authority does. See [Authorization](../../../topics/mailbox-hosting.md#authorization).

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID. ActorID is the recipient.
* FromID (identity) – The sender the actor is asking to receive from.

In JSON the embedded check's fields appear directly in the `Object` value,
beside `FromID`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.messaging.receive_message_action",
  "Object": {
    "Nonce": "b2c3d4e5f6071829",
    "ActorID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "FromID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
