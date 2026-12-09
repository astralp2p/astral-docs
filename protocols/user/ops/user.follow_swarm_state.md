# user.follow_swarm_state

Stream the IDs of the entries in this node's SwarmState, in the order this node indexed them, terminated by `eos`. With `follow` set to `true`, the stream stays open after the `eos` and carries the ID of each entry this node indexes later.

The caller must hold [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md). The operation answers an `error_message` reading `not permitted` if the caller is not authorized.

The operation sends nothing until this node has loaded its SwarmState. A node follows the SwarmState of a linked peer by calling this operation on the peer with `follow` set to `true`, then reads the entries it lacks with [`user.read_swarm_state_entry`](user.read_swarm_state_entry.md).

## Arguments

* follow (bool) – When `true`, the stream stays open after the `eos` and carries the ID of each later entry until the caller closes the stream. Defaults to `false`, which ends the stream after the `eos`.

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `object_id.sha256` object for each entry the SwarmState holds when the call starts, in the order this node indexed them.
* An `eos` object ending that list.
* With `follow` set to `true`, an `object_id.sha256` object for each entry this node indexes after the `eos`. This node never sends a second `eos`.

A query that ends before the list does, because the caller closed the stream or the node stopped, ends without an `eos`.

## Examples

```shellsession
$ astral-query user.follow_swarm_state -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"eos","Object":""}
```

Following the entries added later:

```shellsession
$ astral-query user.follow_swarm_state -follow true -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"eos","Object":""}
{"Type":"object_id.sha256","Object":"data1..."}
```
