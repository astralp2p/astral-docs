# apphost.list_group

Stream the app groups of the swarm that match every filter given, the oldest first, terminated by `eos`. Without a filter, the operation streams every group. An app looks for the groups it may join by `purpose`.

The groups are the ones the SwarmState of this node holds whose `Host` is or was a member of the swarm, so a group that another node created appears once the two have synced.

## Authorization

Asks [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md)`{}` before it reads SwarmState. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| apphost | `actor == Node` |
| apphost | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

To find the members of a group, the operation asks the same role and [`mod.apphost.app_group_member_role`](../types/mod.apphost.app_group_member_role.md)`{GroupID}` for the group's creator and for the subject of each contract that names the group. An app that does not pass both is no member and is left out. An app whose host was expelled is left out by the first.

## Arguments

* name (string8) – Keep the group with this name.
* purpose (string8) – Keep the groups with this purpose.
* joined (bool) – Keep the groups the caller is a member of. Defaults to `false`.
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller does not hold the hosted identity role.
* An `error_message` reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` if SwarmState or the contract index cannot be read.
* A stream of [`mod.apphost.app_group_info`](../types/mod.apphost.app_group_info.md) objects terminated by `eos`.

## Examples

```shellsession
$ astral-query apphost.list_group -purpose wiki -out json
{"Type":"mod.apphost.app_group_info","Object":{"ID":"data1...","Name":"Home wiki","Purpose":"wiki","CreatedBy":"024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766","CreatedAt":"2026-12-31T10:00:00Z","Members":["024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766"]}}
{"Type":"eos","Object":null}
```
