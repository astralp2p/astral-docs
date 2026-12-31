# mod.mcp.manage_agent_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
create, list and delete MCP agents. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`mcp.create_agent`](../ops/mcp.create_agent.md),
[`mcp.list_agents`](../ops/mcp.list_agents.md) and [`mcp.delete_agent`](../ops/mcp.delete_agent.md)
submit it, once each.

The action reaches every agent's access token: `mcp.list_agents` streams them. It is allowed for
the node's user, the node, and the node's [manager](../../sys/README.md#manager), the manager only
for a query that originates on this node. A query over a link and a query from an MCP agent do not
pass the manager rule. A node that holds the swarm manager role is not allowed. It ignores
`AgentID`: a holder manages every agent. Any other identity is refused unless the external
authority allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* AgentID (identity) – The agent the operation names. Nil for `mcp.create_agent`, which names none yet, and for `mcp.list_agents`.

In JSON the embedded check's fields appear directly in the `Object` value, beside `AgentID`, not
under a `Check` key. A nil `AgentID` is `null`.

## Example

```json
{
  "Type": "mod.mcp.manage_agent_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AgentID": null
  }
}
```
