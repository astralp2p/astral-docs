# mod.apphost.approve_custom_request_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to answer an app request, which the app's host files as a
[`mod.apphost.signed_custom_request`](mod.apphost.signed_custom_request.md).
When evaluating the request the auth module matches a permit to the action by
object type.

[`user.answer_request`](../../user/ops/user.answer_request.md) asks for it for the
caller when it approves or declines a request of this kind, and for the key
that signs the answer. The host asks for it for the issuer of each
[`mod.user.signed_approval`](../../user/types/mod.user.signed_approval.md) and
[`mod.user.signed_decline`](../../user/types/mod.user.signed_decline.md) it
reads, and closes the request only on an answer whose issuer may answer now
([`mod.apphost.custom_request_result`](mod.apphost.custom_request_result.md)).
The handlers look the request up by `RequestID`, and allow nothing for a
request SwarmState does not hold. Who they allow follows the request's
[level](mod.apphost.approver_level.md):

* `user`: the user alone. The handler is not node-local, so the user may pass
  the permit on with a contract that names the action, and an identity that
  holds it through such a chain may call `user.answer_request`. The answer is
  still signed with the user key, so such a caller is answered `no power`
  unless it may also sign as the user
  ([`user.answer_request`, Signers](../../user/ops/user.answer_request.md#signers)),
  and the host acts only on an answer whose issuer is the user.
* `manage_swarm`: the user, by the same handler, and every node that holds
  [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md). The handler
  for a holder is node-local: a holder answers as itself, with its node key,
  and passes the permit on to nobody.

The user module also allows this node's appointed
[manager](../../sys/README.md#manager) on this node, for a query that
originates on this node, as it allows every approve action. The manager's
answer is signed with the node key or the user key, never with its own
([`user.answer_request`](../../user/ops/user.answer_request.md#signers)), so the
host acts on it only when that key may answer.

No request may ask for this action
([`apphost.request_contract`](../ops/apphost.request_contract.md)), so an app
cannot ask for the power to approve its own requests. A permit carrying
constraints is refused. This action evaluates no constraint.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* RequestID (object_id) – Entry ID of the stored `mod.apphost.signed_custom_request` to answer.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.apphost.approve_custom_request_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
