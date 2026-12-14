# mod.user.swarm_member_left

Emitted by user when a node leaves the node's [Local Swarm](../../../core-definitions/local-swarm.md) member set: the node is expelled or voided ([user, Memberships](../README.md#memberships)), the node's last Membership expires, or the active contract changes or is cleared. It travels as the `Data` of a [`mod.events.event`](../../events/types/mod.events.event.md) to the node's own receivers and never leaves the node.

The user module emits it from the observer pass that emits [`mod.user.swarm_member_joined`](mod.user.swarm_member_joined.md), which reads the member set from SwarmState ([user, Events](../README.md#events)). It emits one `mod.user.swarm_member_left` per node gone from the set it last emitted events for, and nothing when the set is unchanged. An expulsion emits one event, one pass after SwarmState adds it. A cleared active contract emits one for every member. The pass wakes at the earliest future `ExpiresAt` of the Membership of a member other than this node, so the user module emits `mod.user.swarm_member_left` for a member whose last Membership expires at that `ExpiresAt`. A member with several Memberships leaves only when the latest of them expires. The expiry of the node's own Membership wakes no pass. The module emits nothing while it does not yet know the user's expulsions.

## Fields

* NodeID (identity) – The node that left.

## Example

```json
{
  "Type": "mod.user.swarm_member_left",
  "Object": {
    "NodeID": "035d6bfc7818844824354bd5ba1b7c08510139de14aa574e3f53a490814e3eab0e"
  }
}
```
