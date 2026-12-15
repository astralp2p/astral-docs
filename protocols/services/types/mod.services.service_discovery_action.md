# mod.services.service_discovery_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) authorizing one
service on one contributing node.
[`services.discover`](../ops/services.discover.md) shows a holder every
offering of the service on that node, private providers included. Without it,
a swarm caller sees only open providers and other callers see nothing; see
[Visibility](../ops/services.discover.md#visibility). Discovery grants no
permission to invoke offered operations.

The permit's `Constraints` bundle must contain exactly one
[`mod.services.discovery_scope`](mod.services.discovery_scope.md) that allows
the pair. Missing constraints, an empty bundle, multiple objects, or another
object type allow nothing.

The user identity holds the action for every service on every node. Every
node of the swarm that holds
[ManageSwarm](../../user/types/mod.user.manage_swarm_action.md) holds it for
every service on every node, also at the head of a contract chain. No other
node holds it by default: a node without ManageSwarm does not, and this node
does not hold it for itself, though it holds ManageSwarm on a claimed node,
because a local caller carrying no identity is routed as the node's own
identity.

While this node holds ManageSwarm, it allows the action as the issuer of
a contract it signed: the subject of such a contract holds the action here, and
this node as the caller still does not.

A node that carries an app's discovery to a member must hold the action on that
member for every service it names; see
[Discovery in an app's name](../ops/services.discover.md#discovery-in-an-apps-name).
The hosting node then filters the member's offerings by the app's own permits.

Other identities need a signed contract with a scoped permit. An app asks its
host for one with
[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md),
which refuses a discovery permit whose constraints do not hold exactly one scope
naming a service before it files the request. Contracts for different services
add up.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* Service (string8) – The service to discover.
* NodeID (identity) – The node contributing the service.

In JSON the embedded action's fields appear directly in the `Object` value,
beside `Service` and `NodeID`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.services.service_discovery_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Service": "player",
    "NodeID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f"
  }
}
```
