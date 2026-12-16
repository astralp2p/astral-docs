# user.follow_swarm_state

Stream the IDs of the entries in this node's SwarmState, in the order this node indexed them, terminated by `eos`. With `follow` set to `true`, the stream stays open after the `eos` and carries the ID of each entry this node indexes later.

The caller must hold [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md). The operation first authorizes the whole swarm, with `EntryID` nil. A caller that is allowed it, such as a member or the user, receives every entry, and the operation authorizes once for the stream. A caller that is refused the whole swarm and is not a hosted app is answered an `error_message` reading `not permitted`. A hosted app is an app whose hosted_app contract from a member SwarmState holds: a [`mod.apphost.hosted_app_action`](../../apphost/types/mod.apphost.hosted_app_action.md) contract that a member issued to the app. For a hosted app, the operation authorizes each entry with `EntryID` set to that entry, and skips the entries the app may not see. An app is allowed the requests and answers that concern it ([apphost, App requests](../../apphost/README.md#app-requests)) and no other entry. A hosted app that may see no entry receives the `eos` alone. An answer that enters SwarmState before the request it names is refused while the request is missing; with `follow` set to `true`, its ID follows the request's ID once the request enters. Any other refused caller gets `not permitted` and no empty stream, because a node whose membership this node does not hold yet reads the refusal as the sign to pull again later ([user, Synchronisation](../README.md#synchronisation)).

With `membership` set to `true`, the caller sends its own membership, a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md), as the first object of the query, and this node reads it before it authorizes the caller. The caller sends its membership within 5 seconds of the query; otherwise the operation answers an `error_message`. When that contract is a membership whose subject is the caller, this node adds it to SwarmState as it adds every entry, by its signatures and its anchor ([user, Admission](../README.md#admission)). This node ignores any other contract, so a read carries no other contract into the set. A membership the set does not admit, such as one of another user, is not stored, and the authorization that follows refuses the caller. [`user.introduce`](user.introduce.md) presents this node's membership this way. Without `membership`, the caller sends nothing.

Right after a start, the operation answers once this node has loaded its SwarmState and its active contract: it waits for both before it authorizes the caller. A node follows the SwarmState of a linked peer by calling this operation on the peer with `follow` set to `true`, then reads the entries it lacks with [`user.read_swarm_state_entry`](user.read_swarm_state_entry.md). [user, Synchronisation](../README.md#synchronisation) draws that follow as a diagram.

## Arguments

* follow (bool) – When `true`, the stream stays open after the `eos` and carries the ID of each later entry until the caller closes the stream. Defaults to `false`, which ends the stream after the `eos`.
* membership (bool) – When `true`, the caller sends its own membership as the first object, within 5 seconds of the query, before this node authorizes it. Defaults to `false`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller is refused the whole swarm and is not a hosted app.
* With `membership` set to `true`, an `error_message` if the first object is not a `mod.auth.signed_contract`.
* With `membership` set to `true`, an `error_message` if the caller sends no membership within 5 seconds of the query.
* An `object_id.sha256` object for each entry the SwarmState holds when the call starts, in the order this node indexed them. A hosted app receives only the entries it may see.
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
