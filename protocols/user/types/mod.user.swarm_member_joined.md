# mod.user.swarm_member_joined

Emitted by user when a node enters the node's [Local Swarm](../../../core-definitions/local-swarm.md) member set. It travels as the `Data` of a [`mod.events.event`](../../events/types/mod.events.event.md) to the node's own receivers and never leaves the node.

The user module reads the member set from SwarmState, in one observer pass that also emits [`mod.user.swarm_member_left`](mod.user.swarm_member_left.md) and [`mod.user.swarm_member_power_changed`](mod.user.swarm_member_power_changed.md) ([user, Events](../README.md#events)). A pass runs after each entry SwarmState admits, once the entry's hooks have run, after each change of the active contract, and at the next expiry of the Membership of a member other than this node or of a member's management contract. It compares the members in force with the set it last emitted events for, and emits one `mod.user.swarm_member_joined` per node new to the set, and nothing when the set is unchanged. A join through SwarmState emits one event, one pass after the Membership is added, and adding the same Membership again emits none. A node whose Membership was in SwarmState when the node started emits no event. The module emits nothing while it does not yet know the user's expulsions.

## Fields

* NodeID (identity) – The node that joined.

## Example

```json
{
  "Type": "mod.user.swarm_member_joined",
  "Object": {
    "NodeID": "035d6bfc7818844824354bd5ba1b7c08510139de14aa574e3f53a490814e3eab0e"
  }
}
```
