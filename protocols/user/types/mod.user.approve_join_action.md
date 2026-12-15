# mod.user.approve_join_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to approve a
[`mod.user.signed_join_request`](mod.user.signed_join_request.md). When
evaluating the request the auth module matches a permit to the action by object
type.

[`user.answer_request`](../ops/user.answer_request.md) asks for it when it
approves a join request. The handler allows the actor only when it is the user.
Only the user adds nodes: no management contract and no manager holds the action
through its role. The handler is not node-local, so a contract the user signs
may pass the permit on. Approving signs the Membership, and each management
contract the request's `Powers` names, with the user key, and writes no
[`mod.user.approval`](mod.user.approval.md).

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
