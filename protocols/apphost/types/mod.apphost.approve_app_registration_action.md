# mod.apphost.approve_app_registration_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission
for the actor to approve the registration of an app, which the app's host files
as a [`mod.apphost.signed_register_identity_request`](mod.apphost.signed_register_identity_request.md).
No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.answer_request`](../../user/ops/user.answer_request.md) asks for it for the
signer, the node or the user that `as` names, when it approves a request of this
kind. The host asks for it for the
issuer of each [`mod.user.approval`](../../user/types/mod.user.approval.md) it reads, and mints
the app only when that issuer may approve now.
[`apphost.register`](../ops/apphost.register.md) asks for it for this
node, with no request, on a node that no user has claimed. Two authorizers decide
it:

* The user and every node that holds the
  [swarm manager](../../user/types/mod.user.swarm_manager_role.md) role.
* The hosting node itself, for a request it filed,
  while `register_auto_approve` is on in its configuration. The setting is off
  by default. On a node that no user has claimed, SwarmState holds no request, so
  the action names none, and the node passes while the setting is
  on. This node passes its self-approval on to nobody.

A signer that holds the action approves with `user.answer_request`. Only the
host approves with no answer: a request it filed, while `register_auto_approve`
is on. No other node approves a registration on its own, a holder of the swarm
manager role included.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* RequestID (object_id) – Entry ID of the stored request to approve. Absent when
  an unclaimed node approves a registration that names no request.

In JSON the embedded check's fields appear directly in the `Object` value, not
under a `Check` key.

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
