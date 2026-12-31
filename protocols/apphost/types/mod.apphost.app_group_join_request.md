# mod.apphost.app_group_join_request

The unsigned body of a request that an app files to join an app group. `FiledBy` is the app, and the app
is the signer: its host signs the body with the key it minted for the app. Wrap the body in
[`mod.apphost.signed_app_group_join_request`](mod.apphost.signed_app_group_join_request.md) before
storing or propagating it.

[`apphost.join_group`](../ops/apphost.join_group.md) files it. The user, or a node that holds the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role, answers it with
[`user.answer_request`](../../user/ops/user.answer_request.md). Its result is a
[`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) that has `FiledBy` as
`Subject`, names the request as `RequestID` and carries
[`mod.apphost.app_group_member_role`](mod.apphost.app_group_member_role.md) for the group.

## Admission

SwarmState admits the request when all of these hold:

* The signature verifies against `FiledBy`.
* The body is well formed: a non-nil `FiledBy`, a `GroupID` that is not zero, and a `Timeout` after
  `FiledAt` and at most 1 hour after it.
* The set holds the app's registration contract: a
  [`mod.apphost.hosted_identity_role`](mod.apphost.hosted_identity_role.md) contract a swarm member issued
  to `FiledBy`. Until then, the request is `NotYet` ([user, Admission](../../user/README.md#admission)).

Admission does not ask for the group. An approval does: it is refused while SwarmState lacks the group, and when no member hosts the app any more.
The request names its group by ID alone. An approver reads the group with
[`user.get_swarm_entry`](../../user/ops/user.get_swarm_entry.md) or
[`apphost.list_group`](../ops/apphost.list_group.md), and goes by its ID, `CreatedBy` and `Host`, not by its name.

## Fields

* FiledBy (identity) – The app that asks to join, and the signer.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It is after FiledAt and at most 1 hour after it. [`apphost.join_group`](../ops/apphost.join_group.md) sets it to exactly 1 hour after FiledAt.
* GroupID (object_id) – The ID of the group: the entry ID of its [`mod.apphost.signed_app_group`](mod.apphost.signed_app_group.md).

The signable text is one ASCII line. A missing GroupID shows as `none`:

```
<filed by> asks to join app group <group id>
```

## Example

```json
{
  "Type": "mod.apphost.app_group_join_request",
  "Object": {
    "FiledBy": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "FiledAt": "2026-12-31T10:00:00Z",
    "Timeout": "2026-12-31T11:00:00Z",
    "GroupID": "data1..."
  }
}
```
