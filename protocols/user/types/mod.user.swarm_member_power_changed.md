# mod.user.swarm_member_power_changed

Emitted by user when the management contracts in force of a node in the node's [Local Swarm](../../../core-definitions/local-swarm.md) member set change: the node gains or loses [ManageSwarm](mod.user.manage_swarm_action.md) or [ManageUserData](mod.user.manage_user_data_action.md) while it stays a member. It travels as the `Data` of a [`mod.events.event`](../../events/types/mod.events.event.md) to the node's own receivers and never leaves the node.

The user module emits it from the observer pass that emits [`mod.user.swarm_member_joined`](mod.user.swarm_member_joined.md) and [`mod.user.swarm_member_left`](mod.user.swarm_member_left.md) ([user, Events](../README.md#events)). For each member, the pass reads which management contracts the member holds at that moment, as every handler reads them ([user, Management contracts](../README.md#management-contracts)), and compares them with what it read at the pass that last emitted events. It emits one `mod.user.swarm_member_power_changed` per member whose management contracts in force differ, and nothing when none differ. A management contract changes them when SwarmState adds it, when it expires, and when it stops counting at read, such as when its issuer no longer holds ManageSwarm. A node new to the set gets [`mod.user.swarm_member_joined`](mod.user.swarm_member_joined.md) alone, and a node gone from it gets [`mod.user.swarm_member_left`](mod.user.swarm_member_left.md) alone.

The pass wakes at the earliest future `ExpiresAt` of a management contract of a member, this node's included, so the event for an expired management contract comes at that `ExpiresAt`. The module emits nothing while it does not yet know the user's expulsions.

The event names the node and not its powers. A receiver that depends on them asks auth again: [`services.discover`](../../services/ops/services.discover.md) re-checks every follow on it.

## Fields

* NodeID (identity) – The member whose management contracts in force changed.

## Example

```json
{
  "Type": "mod.user.swarm_member_power_changed",
  "Object": {
    "NodeID": "035d6bfc7818844824354bd5ba1b7c08510139de14aa574e3f53a490814e3eab0e"
  }
}
```
