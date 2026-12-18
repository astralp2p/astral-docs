# mcp.delete_agent

Delete an agent's mailbox through
[`messaging.delete_mailbox`](../../messaging/ops/messaging.delete_mailbox.md),
then delete its agent record. Correspondents' mail and signed contracts remain.

A missing mailbox does not prevent record deletion. Other mailbox-deletion
failures preserve the agent record for retry. A record already removed during
deletion is tolerated. If mailbox deletion has removed the alias, the remaining
agent record is addressed by its hex identity. `mcp.list_agents` may already
have removed that record.

## Authorization

Asks [`mod.mcp.manage_agent_action`](../types/mod.mcp.manage_agent_action.md)`{AgentID}` before it looks up the agent record. It resolves `identity` first and asks with no `AgentID` when the name does not resolve, so `unknown identity` reaches only a caller that passes. If no row passes, it returns `error_message` `not permitted`. A query from the network gets `error_message` `origin not allowed: network` before the check.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| mcp | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* identity (string8, required) – Agent identity as a hex public key or directory name.

## Returned objects

* An `ack` when removed.
* An `error_message` reading `unknown identity` when the name does not resolve.
* An `error_message` reading `agent not found` when the initial record is absent or cannot be read.
* An `error_message` if mailbox or agent-record deletion fails.

## Examples

```shellsession
$ astral-query mcp.delete_agent -identity scout -out json
{"Type":"ack","Object":null}
```
