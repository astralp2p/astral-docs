# apphost.create_group

Create an app group in the swarm. Used by an app that this node hosts. The node builds a [`mod.apphost.app_group`](../types/mod.apphost.app_group.md) with itself as `Host` and the caller as `CreatedBy`, signs it with its own key, adds the signed group to SwarmState and answers its entry ID, the ID of the group. The caller is the first member of the group. Nobody approves a group.

The operation refuses a name that a group has in the SwarmState of this node. Two nodes that have not synced yet may create groups with one name. Both groups stay, and the newer one is listed under a numbered name ([apphost, App groups](../README.md#app-groups)).

One app creates at most 16 groups. No operation deletes a group.

A node without a user has no SwarmState and answers `this node has no user`. The default gate refuses the operation on an `unclaimed` or a `fresh` node first ([Gate](../README.md#gate)).

## Authorization

Asks [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md)`{}` before it builds the group. If no row passes, it returns `error_message` `not permitted`. The operation answers a query of origin `network` with `origin not allowed: network`, and a query from a web page, one that carries a web origin, with `origin not allowed: <origin>`. The node identity, which a local query that carries no identity runs as, is answered `not permitted`.

| Module | Who passes? |
|--------|-------------|
| apphost | `actor == Node` |
| apphost | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

## Arguments

* name (string8, required) – The name people know the group by, 1 to 64 bytes of printable UTF-8 with no space at either end.
* purpose (string8, required) – What the group is for, 1 to 32 bytes of `a`-`z`, `0`-`9`, `.`, `_` and `-`. Apps find groups by it, and groups may share one.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link, or `origin not allowed: <origin>` if it carries a web origin.
* An `error_message` reading `not permitted` if the caller does not hold the hosted identity role, or is the node identity.
* An `error_message` reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` reading `invalid app group name or purpose` if `name` or `purpose` breaks its rule. Nothing is added.
* An `error_message` reading `an app group with this name exists` if a group has the name. Nothing is added.
* An `error_message` reading `too many app groups` if the caller has created 16 groups. Nothing is added.
* An `error_message` if the group cannot be signed or SwarmState refuses it, for example while SwarmState lacks the app's hosting contract.
* An `object_id.sha256` object, the ID of the group.

## Examples

```shellsession
$ astral-query apphost.create_group -name "Home wiki" -purpose wiki -out json
{"Type":"object_id.sha256","Object":"data1..."}
```
