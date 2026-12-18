# mod.apphost.hosted_identity_role

A [role](../../../core-definitions/role.md): the node hosts the identity. An app, a messaging
participant or an MCP agent holds it through a hosting contract: a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) whose `Issuer` is the hosting node and
whose `Subject` is the hosted identity. The clause is this role, with `Delegation` 0 and no
constraints, and both parties sign the contract.

The host issues the contract when it mints the identity:
[`apphost.register`](../ops/apphost.register.md) for an app once its
registration is approved,
[`sys.register_manager`](../../sys/ops/sys.register_manager.md) for the
manager, and
[`messaging.create_mailbox`](../../messaging/ops/messaging.create_mailbox.md)
and [`mcp.create_agent`](../../mcp/ops/mcp.create_agent.md) for a messaging
participant or an MCP agent. The host holds the key of every identity it mints,
so it signs for both parties: with its own key as issuer and with the new
identity's key as subject. The contract is valid for 10 years, and nothing
renews it. The host of an identity is the issuer of this contract
([App Routing](../../../topics/app-routing.md#the-contract-a-host-issues)).

The role backs `mod.apphost.register_handler_action`, `mod.services.advertise_service_action`,
`mod.objects.read_blueprint_action`, `mod.objects.register_blueprint_action`,
`mod.objects.register_describer_action`, `mod.objects.register_finder_action`,
`mod.objects.register_searcher_action` and `mod.indexing.register_indexer_action`.
[`apphost.request_contract`](../ops/apphost.request_contract.md) and
[`apphost.raise_app_request`](../ops/apphost.raise_app_request.md) ask it directly, for the caller.

The node and every swarm member hold it without a contract. An app never requests it: the host
issues it. A contract passes it on to nobody, so a hosted identity gives it to no other.

A node also reads the contract to find who hosts an identity: the host is the contract's
issuer. These readers look it up:

* Relay admission: a node accepts a query relayed for a caller when the relaying
  node issued the caller an active hosting contract ([App Routing,
  Authorizing the relay](../../../topics/app-routing.md#authorizing-the-relay)).
* Routing: the relay candidates for an app are the issuers of its hosting
  contracts ([App Routing, Resolving the
  host](../../../topics/app-routing.md#resolving-the-host),
  [`apphost.hosts`](../ops/apphost.hosts.md)).
* [`services.discover`](../../services/ops/services.discover.md): a member
  admits a discovery carried for an app when the sending node issued the app
  its hosting contract.

No node makes the user, itself or another member its app. SwarmState rejects a
hosting contract whose subject is the user
([user, Admission](../../user/README.md#admission)). A node indexes no hosting contract whose subject is this node, the user or a
member of its [`Local Swarm`](../../../core-definitions/local-swarm.md)
([App Routing, Reach](../../../topics/app-routing.md#reach)). So no node relays
as the user.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.apphost.hosted_identity_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": null
  }
}
```
