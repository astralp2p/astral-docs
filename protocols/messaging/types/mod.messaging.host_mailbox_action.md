# mod.messaging.host_mailbox_action

Permission question: does `Host` host the mailbox of `ActorID`? It does when
`Host` issued the mailbox identity an active hosting contract: a contract whose
issuer is the hosting node and whose subject is the mailbox, with one
unconstrained permit for this action at `Delegation` 0. The walk of authority
starts at the mailbox, takes the hosting contract whose subject it is, and
continues at the contract's issuer. The root rule allows when the identity the
walk reached is the nonzero `Host`. The rule answers only for a contract's
issuer, never for the actor itself, so no mailbox hosts itself. Nonempty permit
constraints are refused.

[Mailbox Hosting](../../../topics/mailbox-hosting.md#hosting) defines the
contract and index checks. This action grants no relay, send, receive, or
mailbox-read permission: relaying for the mailbox comes from the node's
[`mod.apphost.hosted_app_action`](../../apphost/types/mod.apphost.hosted_app_action.md)
contract to it, a contract of its own beside the hosting contract.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID. ActorID is the mailbox identity.
* Host (identity) – The hosting node, the issuer of the mailbox's hosting contract.

In JSON the embedded action's fields appear directly in the `Object` value,
beside `Host`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.messaging.host_mailbox_action",
  "Object": {
    "Nonce": "c3d4e5f60718293a",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Host": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
