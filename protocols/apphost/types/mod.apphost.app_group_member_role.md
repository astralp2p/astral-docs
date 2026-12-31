# mod.apphost.app_group_member_role

A [role](../../../core-definitions/role.md): the app is a member of one app group. An app holds it for a
group in one of two ways:

* It created the group ([`apphost.create_group`](../ops/apphost.create_group.md)).
* The user or a swarm manager issued it a contract that carries the role for the group, in answer to its
  [`apphost.join_group`](../ops/apphost.join_group.md).

The clause has `Delegation` 0, as every role clause does. Unlike the clause of any other role, it carries
a constraint, exactly one: the ID of the group. A clause without it is refused as `requires constraints`,
and one that holds anything else as `constraints must hold the object ID of one app group, and nothing
else`.

It is a [reserved type](../../auth/README.md#reserved-types): no external authority is asked about it.

A member passes the role on to nobody. The issuer of the contract must hold the role itself, and a swarm
manager holds it for every group. The creator of a group holds it for itself alone, so a contract it
issues lets no other app in.

The role backs no action. A member finds the other members with
[`apphost.list_group`](../ops/apphost.list_group.md), and each app decides what it shares with them.
Membership ends when the contract expires, when its issuer is expelled or is no swarm manager any more, or
when the app's host is expelled. The swarm cannot take back a single contract
([user, Requests and answers](../../user/README.md#requests-and-answers)). The role alone does not tell
that an app's host was expelled, since the contract does not name the host. `apphost.list_group` asks
[`mod.apphost.hosted_identity_role`](mod.apphost.hosted_identity_role.md) beside it, which does.

## Who passes it

| Module | Who passes? |
|--------|-------------|
| apphost | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |
| apphost | `actor` created the group `GroupID`, for the direct caller only |

A contract whose clause names the role for the group passes its subject when the contract's issuer passes
the first row.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.
* GroupID (object_id) – The group the question is about.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.apphost.app_group_member_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "AuthorizesFor": null,
    "GroupID": "data1..."
  }
}
```
