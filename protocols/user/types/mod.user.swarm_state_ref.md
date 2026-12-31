# mod.user.swarm_state_ref

The name of one SwarmState entry, which [`user.follow_swarm_state`](../ops/user.follow_swarm_state.md) streams for each entry. [`user.read_swarm_state_entry`](../ops/user.read_swarm_state_entry.md) answers the entry `ID` names. The entry's file is `/<Kind>/<ID>` in the VFS `swarmstate` of the node that sent the ref, for a caller that may read that VFS ([user, SwarmState files](../README.md#swarmstate-files)). The file holds the entry's canonical encoding, whose ObjectID is `ID`.

## Fields

* ID (object_id.sha256) – The entry ID: the ObjectID of the stored signed entry.
* Kind (string8) – The entry's object type, the name of the folder that holds its file.

## Example

```json
{
  "Type": "mod.user.swarm_state_ref",
  "Object": {
    "ID": "data1...",
    "Kind": "mod.auth.signed_contract"
  }
}
```

The file of that entry is `/mod.auth.signed_contract/data1...` in the VFS `swarmstate`.
