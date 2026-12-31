# mod.messaging.manage_mailbox_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
create and delete mailboxes. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`messaging.create_mailbox`](../ops/messaging.create_mailbox.md) and
[`messaging.delete_mailbox`](../ops/messaging.delete_mailbox.md) submit it, once each. The [`mcp`](../../mcp/README.md) agent operations create and delete a
mailbox of their own and ask
[`mod.mcp.manage_agent_action`](../../mcp/types/mod.mcp.manage_agent_action.md) instead.

A created mailbox comes with an access token, so the action is allowed for the node's user, the
node, and the node's [manager](../../sys/README.md#manager), the manager only for a query that
originates on this node. A query over a link and a query from an MCP agent do not pass the
manager rule. A node that holds the swarm manager role is not allowed. The action ignores
`MailboxID`: a holder manages every mailbox. Any other identity is refused unless the external
authority allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* MailboxID (identity) – The mailbox the operation names. Nil for `messaging.create_mailbox`, which names none yet, and when the name does not resolve.

In JSON the embedded check's fields appear directly in the `Object` value, beside `MailboxID`,
not under a `Check` key. A nil `MailboxID` is `null`.

## Example

```json
{
  "Type": "mod.messaging.manage_mailbox_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "MailboxID": null
  }
}
```
