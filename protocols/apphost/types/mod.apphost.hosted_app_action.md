# mod.apphost.hosted_app_action

The permit of a hosted_app contract: the contract by which a node states that it
hosts an identity. A hosted_app contract is a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) whose `Issuer` is
the hosting node and whose `Subject` is the hosted identity, an app, a messaging
participant or an MCP agent. The permit has `Delegation` 0 and no constraints,
and both parties sign the contract. In the contract's signable text the permit
shows as the word `hosted_app`:

```
<node> grants <app> hosted_app depth 0 until 2036-12-11 10:00:00
```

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
renews it. The manager's contract also carries the permits
`sys.register_manager` grants it.

No handler answers the action, so the walk of authority never allows it, and
the contract lets the identity act as nobody
([auth, Authority in a swarm](../../auth/README.md#authority-in-a-swarm)). A
node reads the contract only to find who hosts an identity: the host is the
contract's issuer ([App Routing, The contract a host
issues](../../../topics/app-routing.md#the-contract-a-host-issues)). These
readers look it up:

* Relay admission: a node accepts a query relayed for a caller when the relaying
  node issued the caller an active hosted_app contract ([App Routing,
  Authorizing the relay](../../../topics/app-routing.md#authorizing-the-relay)).
* Routing: the relay candidates for an app are the issuers of its hosted_app
  contracts ([App Routing, Resolving the
  host](../../../topics/app-routing.md#resolving-the-host),
  [`apphost.hosts`](../ops/apphost.hosts.md)).
* The hosting handlers of
  [`mod.auth.serve_apps_action`](../../auth/types/mod.auth.serve_apps_action.md)
  and
  [`mod.auth.use_blueprints_action`](../../auth/types/mod.auth.use_blueprints_action.md),
  [`apphost.request_contract`](../ops/apphost.request_contract.md) and
  [`apphost.raise_app_request`](../ops/apphost.raise_app_request.md) admit the
  subject of an active hosted_app contract that this node issued.
* [`services.discover`](../../services/ops/services.discover.md): a member
  admits a discovery carried for an app when the sending node issued the app
  its hosted_app contract.

No node makes the user, itself or another member its app. SwarmState admits a
hosted_app contract when its issuer is a member, and rejects one whose subject
is the user or a member ([user, Admission](../../user/README.md#admission)). A
node indexes no hosted_app contract whose subject is this node, the user or a
member of its [`Local Swarm`](../../../core-definitions/local-swarm.md)
([App Routing, Reach](../../../topics/app-routing.md#reach)). So no node relays
as the user.

No request for permits may ask for this action
([`apphost.request_contract`](../ops/apphost.request_contract.md)).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

In JSON the embedded action's fields appear directly in the `Object` value,
not under an `Action` key.

## Example

```json
{
  "Type": "mod.apphost.hosted_app_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f"
  }
}
```
