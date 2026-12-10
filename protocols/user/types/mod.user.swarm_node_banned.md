# mod.user.swarm_node_banned

The data of an event for a ban of a node that takes effect on this node. It would travel as the `Data` of a [`mod.events.event`](../../events/types/mod.events.event.md) to the node's own receivers and never leave the node.

The user module does not emit it. A node that stores a [`mod.user.signed_expulsion`](mod.user.signed_expulsion.md) closes its links with the banned node and refuses it, and a node that reads the current bans reads them with [`user.list_expelled`](../ops/user.list_expelled.md). The node need not be a member for the ban to take effect: a banned node outside the member set is banned as well.

## Fields

* NodeID (identity) – The node that the user banned.

## Example

```json
{
  "Type": "mod.user.swarm_node_banned",
  "Object": {
    "NodeID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
