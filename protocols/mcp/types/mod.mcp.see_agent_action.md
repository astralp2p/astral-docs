# mod.mcp.see_agent_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
read one MCP agent's record. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`mcp.agent`](../ops/mcp.agent.md) submits it, once, for the agent it names.

The action grants the agent's metadata and no credential: the answer carries no token. It is
allowed for the node's user, the node, and a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role. It ignores `AgentID`: a
holder reads every agent. Any other identity is refused unless the external authority allows it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* AgentID (identity) – The agent the operation names, resolved from the `identity` argument. Nil when the name does not resolve.

In JSON the embedded check's fields appear directly in the `Object` value, beside `AgentID`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.mcp.see_agent_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AgentID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
