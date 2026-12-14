# mod.auth.admin_manage_apps_action

A [`mod.auth.action`](mod.auth.action.md) requesting permission for the actor to
administer the node's app, agent and participant credentials: the
[`apphost`](../../apphost/README.md) access tokens the node issues, the
[`mcp`](../../mcp/README.md) agents, and the
[`messaging`](../../messaging/README.md) participants whose mailboxes the node
hosts. It also covers the node's hosted_app contract to an app, which the
holder may withdraw, and the external authorizer assignments of the
[`auth`](../README.md) module, which decide what an app may do on the node.

The action gates `apphost.create_token`, `apphost.list_tokens`,
`apphost.delete_token`, `apphost.withdraw_hosted_app`, `auth.set_authorizer`,
`auth.list_authorizers`, `auth.remove_authorizer`, `mcp.create_agent`,
`mcp.list_agents`, `mcp.delete_agent`, `messaging.create_mailbox` and
`messaging.delete_mailbox`. Each operation submits the action before it reads
or changes a credential, a hosted_app contract or an assignment, and answers a
refused caller with an `error_message` reading `not permitted`.

Two further operations submit the action as an administrative override rather
than a gate. [`apphost.bind`](../../apphost/ops/apphost.bind.md) and
[`apphost.cancel`](../../apphost/ops/apphost.cancel.md) restrict a caller to the
handlers and queries its own session owns; a holder of this action reaches those
another session owns, and for `apphost.cancel` those no session owns. Both
submit the requesting session's authenticated identity as the actor, never the
caller the query names, so a token-less session holds nothing here. Neither
operation refuses a caller that does not hold the action — it keeps its own
records.

Listing is administration, not a separate read tier. `apphost.list_tokens` and
`mcp.list_agents` hand out the bearer credentials they enumerate, and a bearer
of an access token acts as the identity the token authenticates.

An MCP agent's credential and a messaging participant's credential are apphost
access tokens, so one action covers the credentials of all three protocols.

`apphost.create_token`, `apphost.list_tokens`, `apphost.delete_token`,
`apphost.withdraw_hosted_app`, `mcp.create_agent`, `mcp.list_agents`,
`mcp.delete_agent`, `messaging.create_mailbox` and `messaging.delete_mailbox`
also answer `origin not allowed: network` to a query that arrived over a
[`Link`](../../../core-definitions/link.md), whatever the caller holds, before
they submit the action. `messaging.create_mailbox` and
`messaging.delete_mailbox` answer `origin not allowed: mcp` to a query that an
MCP agent sent, too. The three `auth` operations refuse no origin themselves.

A permit for this action carries no constraints. A permit whose `Constraints`
bundle is non-empty is refused rather than granted in full.

The user identity and the node's own identity hold this action by default. A
local caller that carries no identity acts as the node's own identity. Any
other identity holds the action through a
[`mod.auth.signed_contract`](mod.auth.signed_contract.md) the node has indexed.

The node's [manager](../../sys/README.md#manager) holds this action on its own
node by appointment, not by contract, for a query that originates on the node.
A query that arrived over a link, or that an MCP agent sent, does not admit it.
The rule holds in every node state, `claimed` included, so the manager can
mint an access token of the user with `apphost.create_token`. It answers for
the manager alone: no contract chain extends it, and a contract the manager
issues does not carry the action.

Apart from the manager, an app, an agent or another participant holds this
action only through a contract it receives. No request asks for it:
[`apphost.register`](../../apphost/ops/apphost.register.md) asks for no permits,
and [`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
and [`sys.register_manager`](../../sys/ops/sys.register_manager.md) refuse a
permit for it as an action no request may ask for. A holder mints or reads
another identity's credentials.

## Fields

* Action ([`mod.auth.action`](mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.auth.admin_manage_apps_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
