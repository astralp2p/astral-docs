# mod.messaging.hosted_mailbox_role

A [role](../../../core-definitions/role.md): the node hosts the identity's mailbox. It is held
through a mailbox hosting contract: a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) whose `Issuer` is the hosting node and
whose `Subject` is the mailbox identity. The clause is this role, with `Delegation` 0 and no
constraints, and the contract carries no other clause.
[`messaging.create_mailbox`](../ops/messaging.create_mailbox.md) issues it.

The node holds the role without a contract. A node reads the contract to find who hosts a
mailbox: the host is the contract's issuer.
[Mailbox Hosting](../../../topics/mailbox-hosting.md#hosting) defines the contract and index
checks.

The role backs no action. [`messaging.send_message`](../ops/messaging.send_message.md),
[`messaging.list_messages`](../ops/messaging.list_messages.md),
[`messaging.read_messages`](../ops/messaging.read_messages.md),
[`messaging.wait`](../ops/messaging.wait.md) and
[`messaging.archive`](../ops/messaging.archive.md) ask it directly, for the caller's own
mailbox. It grants no relay, and no read of another identity's mailbox
([`mod.messaging.read_mailbox_action`](../../auth/README.md#apphost-services-messaging) does).

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.messaging.hosted_mailbox_role",
  "Object": {
    "Nonce": "c3d4e5f60718293a",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": null
  }
}
```
