# mod.apphost.app_group_info

An app group as [`apphost.list_group`](../ops/apphost.list_group.md) answers it: what its
[`mod.apphost.app_group`](mod.apphost.app_group.md) says, and its members at the time of the call.

## Fields

* ID (object_id) – The ID of the group: the entry ID of its [`mod.apphost.signed_app_group`](mod.apphost.signed_app_group.md).
* Name (string8) – The name of the group, unique in the swarm. [`apphost.join_group`](../ops/apphost.join_group.md) takes it. It differs from the `Name` of the group's body when an older group has that name ([apphost, App groups](../README.md#app-groups)).
* Purpose (string8) – What the group is for.
* CreatedBy (identity) – The app that created the group.
* CreatedAt (time) – Time the group was created.
* Members ([]identity) – The apps in the group now, the creator first while it is a member.

## Example

```json
{
  "Type": "mod.apphost.app_group_info",
  "Object": {
    "ID": "data1...",
    "Name": "Home wiki",
    "Purpose": "wiki",
    "CreatedBy": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
    "CreatedAt": "2026-12-31T10:00:00Z",
    "Members": [
      "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766"
    ]
  }
}
```
