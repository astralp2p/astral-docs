# user.swarm_status

List all nodes currently in the user's swarm, with their alias and link
status. A node belongs to the swarm when SwarmState holds a Membership of it
that counts: issued by the user, or by a node that holds ManageSwarm whose chain
reaches the user, in force, and with neither the node nor a node in its chain
expelled ([Memberships](../README.md#memberships)). This node is listed too.

The caller must hold `mod.user.see_swarm_action`. Answers an `error_message` reading `no active contract` if
this node has no active contract. Answers `not permitted` if the caller is not
authorized.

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
