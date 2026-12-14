# mod.user.approve_join_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to approve a
[`mod.user.signed_join_request`](mod.user.signed_join_request.md). When
evaluating the request the auth module matches a permit to the action by object
type.

[`user.answer_request`](../ops/user.answer_request.md) asks for it when it
approves a join request. The handler allows the user, and every node that
holds [ManageSwarm](mod.user.manage_swarm_action.md) other than this node. A
Membership alone does not carry the action. A second handler, node-local,
allows this node's appointed [manager](../../sys/README.md#manager), for a query that originates on this node; the manager holds the
action by appointment, and no contract passes that on. This node does not hold it as itself through its own ManageSwarm, since a
local caller carrying no identity is routed as the node's own identity. The
handler is not node-local, so a contract the user or a holder signs may pass
the permit on. Approving signs the membership with the user key and writes no
[`mod.user.approval`](mod.user.approval.md). Only the user, this node's manager
and a caller that may sign as the user choose that key; any other caller that
holds the action is answered `no power`
([`user.answer_request`, Signers](../ops/user.answer_request.md#signers)). A node that holds ManageSwarm
brings a node in with its node key through
[`user.adopt`](../ops/user.adopt.md), under
[`mod.user.adopt_node_action`](mod.user.adopt_node_action.md): that path
answers no request and asks for no approve action.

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
  "Type": "mod.user.approve_join_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
