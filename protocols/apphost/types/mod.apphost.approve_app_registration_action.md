# mod.apphost.approve_app_registration_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to approve the registration of an app, which the app's host files
as a [`mod.apphost.signed_register_identity_request`](mod.apphost.signed_register_identity_request.md).
When evaluating the request the auth module matches a permit to the action by
object type.

[`user.answer_request`](../../user/ops/user.answer_request.md) asks for it for the
caller when it approves a request of this kind. The host asks for it for the
issuer of each [`mod.user.approval`](../../user/types/mod.user.approval.md) it reads, and mints
the app only when that issuer may approve now.
[`apphost.register`](../ops/apphost.register.md) asks for it for this
node, with no request, on a node that no user has claimed. Three handlers
decide it:

* The user module allows the user, and every node that holds
  [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md). The handler
  is not node-local, so the user or a holder may pass the permit on with a
  contract that names the action, and an identity that holds it through such a
  chain may approve.
* The user module also allows this node's appointed
  [manager](../../sys/README.md#manager), for a query that originates on this
  node. The handler is node-local: the manager holds the action by
  appointment, and no contract passes that on. Its approval is signed with the
  node key or the user key, never with its own
  ([`user.answer_request`](../../user/ops/user.answer_request.md#signers)).
* The apphost module allows the hosting node itself, for a request it filed,
  while `register_self_approve` is on in its configuration. The setting is off
  by default. On a node that no user has claimed, SwarmState holds no request, so
  the action names none, and the handler allows the node while the setting is
  on. The handler is node-local, so the host passes its self-approval on to
  nobody.

A permit carrying constraints is refused. This action evaluates no constraint.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* RequestID (object_id) – Entry ID of the stored request to approve. Absent when
  an unclaimed node approves a registration that names no request.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.apphost.approve_app_registration_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
