# messaging.delete_mailbox

Remove a mailbox: revoke all its apphost tokens and local grants, unset its
alias, and delete its index entry and owned mail, including archived mail.
Correspondents' copies and signed contracts remain.

[Deletion and retry
behavior](../../../topics/mailbox-hosting.md#expiry-and-deletion) defines
partial failures and in-flight sends. An MCP agent is removed through
[`mcp.delete_agent`](../../mcp/ops/mcp.delete_agent.md), which also deletes its
record.

## Authorization

Asks [`mod.messaging.manage_mailbox_action`](../types/mod.messaging.manage_mailbox_action.md)`{MailboxID}`, naming the mailbox, before it removes anything. If no row passes, it returns `error_message` `not permitted`, also for a name that does not resolve, so `unknown identity` reaches an authorized caller only. A `network` or `mcp` query is answered `origin not allowed: <origin>` before authorization.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| messaging | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* identity (string8, required) – Mailbox identity as a hex public key or directory name.

## Returned objects

* An `ack` when removed.
* An `error_message` reading `unknown identity` when the name does not resolve.
* An `error_message` reading `identity not found` for the zero identity or an identity absent from the mailbox index. Nothing is revoked.
* An `error_message` on index lookup, token/grant revocation, alias removal, or mailbox deletion failure.

## Examples

```shellsession
$ astral-query messaging.delete_mailbox -identity scout -out json
{"Type":"ack","Object":null}
```
