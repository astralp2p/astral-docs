# messaging.delete_mailbox

Remove a mailbox: revoke all its apphost tokens and local grants, unset its
alias, and delete its index entry and owned mail, including archived mail.
Correspondents' copies and signed contracts remain.

The caller must hold
[`mod.messaging.manage_mailbox_action`](../types/mod.messaging.manage_mailbox_action.md) for the
mailbox. The node's user, the node and the node's [manager](../../sys/README.md#manager) hold it,
for every mailbox and the manager for a query that originates on this node only; a node that
holds the swarm manager role does not hold it.
A `network` or `mcp` query is answered `origin not allowed: <origin>` before
authorization; a denied caller is answered `not permitted`, also for a name that does not
resolve, so `unknown identity` reaches an authorized caller only. [Deletion and retry
behavior](../../../topics/mailbox-hosting.md#expiry-and-deletion) defines
partial failures and in-flight sends. An MCP agent is removed through
[`mcp.delete_agent`](../../mcp/ops/mcp.delete_agent.md), which also deletes its
record.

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
