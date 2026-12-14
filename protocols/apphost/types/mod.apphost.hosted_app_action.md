# mod.apphost.hosted_app_action

The permit of a hosted_app contract: the one contract by which a node attests
that it hosts an app. A hosted_app contract is a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) whose `Issuer` is
the hosting node and whose `Subject` is the app. It carries exactly this
permit, with `Delegation` 0 and no constraints, and both parties sign it
([App Routing, The contract a host issues](../../../topics/app-routing.md#the-contract-a-host-issues)).
In the contract's signable text the permit shows as the word `hosted_app`:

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
renews it. [`apphost.withdraw_hosted_app`](../ops/apphost.withdraw_hosted_app.md)
takes it back on one node.

The action asks whether `Host` hosts the app `ActorID`: whether `Host` issued
the app an active hosted_app contract. The walk of authority starts at the app,
finds a contract whose subject is the app and that carries this permit, and
continues at that contract's issuer
([auth, Authority in a swarm](../../auth/README.md#authority-in-a-swarm)). One
handler decides the action: it allows when the identity the walk reached is
`Host`. The handler answers only for a contract's issuer, never for the actor
itself, so no identity holds the action as itself, and an app never hosts
itself. The contract is the host's attestation, not a delegation of the host's
powers: it lets the host vouch for the app, and it never lets the app act as
the node ([`Contract`](../../../core-definitions/contract.md)).

These readers ask for the action or look the contract up:

* Relay admission: a node accepts a query relayed for an app when the relaying
  node hosts the app ([App Routing, Authorizing the
  relay](../../../topics/app-routing.md#authorizing-the-relay)).
* Host resolution: the hosts of an app are the issuers of its hosted_app
  contracts ([App Routing, Resolving the
  host](../../../topics/app-routing.md#resolving-the-host),
  [`apphost.hosts`](../ops/apphost.hosts.md)).
* The hosting handlers of
  [`mod.auth.serve_apps_action`](../../auth/types/mod.auth.serve_apps_action.md)
  and
  [`mod.auth.use_blueprints_action`](../../auth/types/mod.auth.use_blueprints_action.md),
  and [`apphost.request_contract`](../ops/apphost.request_contract.md), admit
  the subject of an active hosted_app contract that this node issued.
* [`services.discover`](../../services/ops/services.discover.md): a member
  admits a discovery carried for an app when the sending node hosts the app.

No node makes the user, itself or another member its app. SwarmState admits a
hosted_app contract only when its issuer is a member, and rejects one whose
subject is the user or its issuer, or that carries another permit beside this
one, a `Delegation` above 0 or constraints
([user, Admission](../../user/README.md#admission)). A node indexes no
hosted_app contract whose subject is this node, the user or a member of its
[`Local Swarm`](../../../core-definitions/local-swarm.md), and none whose
issuer the user expelled ([App Routing, Reach](../../../topics/app-routing.md#reach)).
So no node relays as the user.

No request for permits may ask for this action
([`apphost.request_contract`](../ops/apphost.request_contract.md)).

A permit carrying constraints is refused. This action evaluates no constraint.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID. ActorID is the app, the caller a node relays for.
* Host (identity) – The node that must be the issuer of the app's hosted_app contract.

In JSON the embedded action's fields appear directly in the `Object` value,
beside `Host`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.apphost.hosted_app_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f",
    "Host": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
