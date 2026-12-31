# mod.services.discover_service_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) authorizing one
service on one contributing node. No [chain root](../../auth/README.md#chain-roots) answers it, so
a contract that names it grants only what the
[external authority](../../auth/README.md#external-authority) allows its issuer, and no approver passes
a request for it.
[`services.discover`](../ops/services.discover.md) shows a holder every
offering of the service on that node, private providers included. Without it,
a swarm caller sees only open providers and other callers see nothing; see
[Visibility](../ops/services.discover.md#visibility). Discovery grants no
permission to invoke offered operations.

The clause's `Constraints` bundle must contain exactly one
[`mod.services.discovery_scope`](mod.services.discovery_scope.md) that allows
the pair. Missing constraints, an empty bundle, multiple objects, or another
object type allow nothing.

The user identity holds the action for every service on every node. A
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) holds it for every service on
every node, each for itself as the direct caller. No other identity holds it unless the external
authority allows it.

[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md) still refuses a
discovery clause whose constraints do not hold exactly one scope naming a service, before it files
the request.

A node that carries an app's discovery to a member receives private offerings
only when it holds the action on that member for every service it names. Another
member of the swarm that does not hold it receives open offerings alone; see
[Discovery in an app's name](../ops/services.discover.md#discovery-in-an-apps-name).
The hosting node then filters the member's offerings for the app by [Visibility](../ops/services.discover.md#visibility).

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Service (string8) – The service to discover.
* NodeID (identity) – The node contributing the service.

In JSON the embedded check's fields appear directly in the `Object` value,
beside `Service` and `NodeID`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.services.discover_service_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Service": "player",
    "NodeID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f"
  }
}
```
