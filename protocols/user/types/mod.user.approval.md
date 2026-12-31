# mod.user.approval

The unsigned body of an answer of yes to a stored request. Issuer signs it.
Wrap it in [`mod.user.signed_approval`](mod.user.signed_approval.md) before
storing or propagating it.

An approval answers an app registration request, a contract request, an app
request or a request to join an app group. A join
request and an expel request have none: the user key's signature on the
membership ([`mod.user.contract_signature`](mod.user.contract_signature.md))
answers a join, and the signed expulsion answers an expel request.

An approval is a trace and a trigger, and it grants nothing. The node that
produces the request's result acts on it, and the result counts without it.
An approval and a decline of the same request both stay, and neither changes
the request's status ([`mod.user.request_status`](mod.user.request_status.md)).
Nodes cannot tell when an answer was signed, so answering nodes do not sign an
answer to a request whose Timeout has passed.

Which identity may approve a request depends on its kind. The answer action of
the kind decides: for an app registration,
[`mod.apphost.approve_app_registration_action`](../../apphost/types/mod.apphost.approve_app_registration_action.md),
and for a contract request,
[`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md),
and for an app request or a request to join an app group, a holder of the
[swarm manager](mod.user.swarm_manager_role.md) role.
[`user.answer_request`](../ops/user.answer_request.md) signs an approval of an
app registration, a contract request, an app request or a request to join an app group with the key that `as`
names, this node's or the user's. It signs none
for an expel request, which the user's
[`mod.user.signed_expulsion`](mod.user.signed_expulsion.md) answers.

SwarmState admits an approval once it holds the request that `RequestID` names,
and only when the issuer is the user or a member of the swarm. Whether the
issuer had the power to approve is checked when the approval is read, not when it is admitted.

## Fields

* Issuer (identity) – Identity that answers and signs the approval.
* RequestID (object_id) – Entry ID of the stored signed request it answers, for
  example a
  [`mod.apphost.signed_register_identity_request`](../../apphost/types/mod.apphost.signed_register_identity_request.md)
  or [`mod.apphost.signed_app_request`](../../apphost/types/mod.apphost.signed_app_request.md)
  or [`mod.apphost.signed_app_group_join_request`](../../apphost/types/mod.apphost.signed_app_group_join_request.md).
  It is not the ID of the unsigned request body.

The signable text is one ASCII line:

```
<issuer> approves request <request id>
```

A missing RequestID shows as `none`.

## Example

```json
{
  "Type": "mod.user.approval",
  "Object": {
    "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
