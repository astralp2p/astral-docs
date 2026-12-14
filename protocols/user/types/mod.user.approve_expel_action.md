# mod.user.approve_expel_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to approve a
[`mod.user.signed_expel_request`](mod.user.signed_expel_request.md). When
evaluating the request the auth module matches a permit to the action by object
type.

The handler allows the user, and every node that holds
[ManageSwarm](mod.user.manage_swarm_action.md) other than this node. A
Membership alone does not carry the action. A second handler, node-local,
allows this node's appointed [manager](../../sys/README.md#manager), for a query that originates on this node; the manager holds the
action by appointment, and no contract passes that on. This node does not hold
it as itself through its own ManageSwarm, since a local caller carrying no identity is
routed as the node's own identity. The handler is not node-local, so a contract
the user or a holder signs may pass the permit on.
[`user.answer_request`](../ops/user.answer_request.md) asks for it for the
caller when it answers an expel request, `approve` or `decline`. An `approve`
signs the [`mod.user.signed_expulsion`](mod.user.signed_expulsion.md) of the
request's subject with the user key (a ManageSwarm holder's expel: pending
operator decision).

No request for permits may ask for this action
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

A permit carrying constraints is refused. This action evaluates no constraint.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* RequestID (object_id) – Entry ID of the stored request to approve.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.user.approve_expel_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
