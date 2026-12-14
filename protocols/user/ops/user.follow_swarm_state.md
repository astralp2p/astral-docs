# user.follow_swarm_state

Stream the names of the entries in this node's SwarmState, in the order this node indexed them, terminated by `eos`. With `follow` set to `true`, the stream stays open after the `eos` and carries the name of each entry this node indexes later.

An entry's name is `<kind>/<id>`: the entry's object type, then its entry ID. It names the file `/swarmstate/<kind>/<id>` of this node's VFS, which holds the entry ([user, SwarmState entries](../README.md#swarmstate-entries)). A node follows the SwarmState of a linked peer by calling this operation on the peer with `follow` set to `true`, then reads each entry it lacks from the peer's VFS with [`vfs.read`](../../vfs/ops/vfs.read.md), one file per query. [user, Synchronisation](../README.md#synchronisation) draws that follow as a diagram.

The operation lists only the entries the SwarmState holds: entries this node has verified and admitted. A file under `/swarmstate` that this node left out of its copy is not listed.

The caller must hold [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md). The operation answers an `error_message` reading `not permitted` if the caller is not authorized. A member whose Membership this node lacks is refused until this node holds it: [`user.introduce`](user.introduce.md) sends it with [`user.exchange_membership`](user.exchange_membership.md).

Right after a start, the operation answers once this node has loaded its SwarmState and its active contract: it waits for both before it authorizes the caller.

## Arguments

* follow (bool) – When `true`, the stream stays open after the `eos` and carries the name of each later entry until the caller closes the stream. Defaults to `false`, which ends the stream after the `eos`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller is not authorized.
* A `string16` object, the name `<kind>/<id>`, for each entry the SwarmState holds when the call starts, in the order this node indexed them.
* An `eos` object ending that list.
* With `follow` set to `true`, a `string16` object for each entry this node indexes after the `eos`. This node never sends a second `eos`.

A query that ends before the list does, because the caller closed the stream or the node stopped, ends without an `eos`.

## Examples

```shellsession
$ astral-query user.follow_swarm_state -out json
{"Type":"string16","Object":"mod.auth.signed_contract/data1..."}
{"Type":"string16","Object":"mod.user.signed_join_request/data1..."}
{"Type":"eos","Object":""}
```

Following the entries added later:

```shellsession
$ astral-query user.follow_swarm_state -follow true -out json
{"Type":"string16","Object":"mod.auth.signed_contract/data1..."}
{"Type":"eos","Object":""}
{"Type":"string16","Object":"mod.user.signed_approval/data1..."}
```
