# mod.messaging.host_mailbox_action

The permit of a mailbox hosting contract: the contract by which a node states
that it hosts an identity's mailbox. Its `Issuer` is the hosting node and its
`Subject` is the mailbox identity. The permit has `Delegation` 0 and no
constraints, and the contract carries no other permit.
[`messaging.create_mailbox`](../ops/messaging.create_mailbox.md) issues it.

No handler answers the action, so the walk of authority never allows it. A node
reads the contract only to find who hosts a mailbox: the host is the contract's
issuer. [Mailbox Hosting](../../../topics/mailbox-hosting.md#hosting) defines
the contract and index checks. This action grants no relay, send, receive, or
mailbox-read permission.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

In JSON the embedded action's fields appear directly in the `Object` value,
not under an `Action` key.

## Example

```json
{
  "Type": "mod.messaging.host_mailbox_action",
  "Object": {
    "Nonce": "c3d4e5f60718293a",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
