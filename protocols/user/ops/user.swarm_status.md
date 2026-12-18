# user.swarm_status

List all nodes currently in the user's swarm, with their alias and link
status. A node belongs to the swarm when SwarmState holds a membership of it
in force (a `mod.auth.signed_contract` from the user that is a Membership, or one
from a manager node whose own Membership from the user carries the
[swarm manager](../types/mod.user.swarm_manager_role.md) role and is in force) and the user has not expelled the node or that manager node. This node is listed too.

Answers an `error_message` reading `no active contract` if
this node has no active contract.

## Authorization

Asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{}` before it lists the nodes of the swarm. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

This operation takes no arguments.

## Returned objects

The operation streams one `mod.users.swarm_member` per node in the swarm, then
an `eos`. An `error_message` is returned instead if encoding fails.

## Examples

```shellsession
$ astral-query user.swarm_status -out json
{"Type":"mod.users.swarm_member","Object":{"Identity":"...","Alias":"phone","Linked":true}}
{"Type":"mod.users.swarm_member","Object":{"Identity":"...","Alias":"laptop","Linked":false}}
{"Type":"eos","Object":""}
```
