# user.follow_swarm_state

Stream a [`mod.user.swarm_state_ref`](../types/mod.user.swarm_state_ref.md) for each entry in this node's SwarmState, in the order this node indexed them, terminated by `eos`. With `follow` set to `true`, the stream stays open after the `eos` and carries the ref of each entry this node indexes later. A ref names the entry's ID and kind, and so the entry's file, which the caller reads with [`vfs.read`](../../vfs/ops/vfs.read.md) ([user, SwarmState files](../README.md#swarmstate-files)).

A caller that is allowed the whole swarm, such as a member or the user, receives every entry, and the operation authorizes once for the stream. A hosted app is an app to which a member issued a contract that carries the [`mod.apphost.hosted_identity_role`](../../apphost/types/mod.apphost.hosted_identity_role.md) clause, and that SwarmState holds. An app is allowed the requests and answers that concern it and the contracts whose issuer or subject it is ([apphost, App requests](../../apphost/README.md#app-requests)), and no other entry. A hosted app that may see no entry receives the `eos` alone. An answer that enters SwarmState before the request it names is refused while the request is missing; with `follow` set to `true`, its ref follows the request's ref once the request enters. Any other refused caller gets `not permitted` and no empty stream, because a node whose membership this node does not hold yet reads the refusal as the sign to pull again later ([user, Synchronisation](../README.md#synchronisation)).

The caller sends nothing. A node whose membership this node does not hold yet learns it by a join, by its own follow of a member, or by [`user.exchange_membership`](user.exchange_membership.md).

Right after a start, the operation answers once this node has loaded its SwarmState and its active contract: it waits for both before it authorizes the caller. A node follows the SwarmState of a linked peer by calling this operation on the peer with `follow` set to `true`, then reads each entry it lacks with [`vfs.read`](../../vfs/ops/vfs.read.md) of the path its ref names. [user, Synchronisation](../README.md#synchronisation) draws that follow as a diagram.

## Authorization

Asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{}` for the whole swarm before it streams a ref. If no row passes and the caller is not a hosted app, it returns `error_message` `not permitted`. For a hosted app that no row passes for the whole swarm, it then asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{EntryID}` for each entry before it streams that entry's ref, and skips an entry no row passes.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

* follow (bool) – When `true`, the stream stays open after the `eos` and carries the ref of each later entry until the caller closes the stream. Defaults to `false`, which ends the stream after the `eos`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller is refused the whole swarm and is not a hosted app.
* A `mod.user.swarm_state_ref` object for each entry the SwarmState holds when the call starts, in the order this node indexed them. A hosted app receives only the entries it may see.
* An `eos` object ending that list.
* With `follow` set to `true`, a `mod.user.swarm_state_ref` object for each entry this node indexes after the `eos`. This node never sends a second `eos`.

A query that ends before the list does, because the caller closed the stream or the node stopped, ends without an `eos`.

## Examples

```shellsession
$ astral-query user.follow_swarm_state -out json
{"Type":"mod.user.swarm_state_ref","Object":{"ID":"data1...","Kind":"mod.auth.signed_contract"}}
{"Type":"mod.user.swarm_state_ref","Object":{"ID":"data1...","Kind":"mod.user.signed_expulsion"}}
{"Type":"eos","Object":""}
```

Following the entries added later:

```shellsession
$ astral-query user.follow_swarm_state -follow true -out json
{"Type":"mod.user.swarm_state_ref","Object":{"ID":"data1...","Kind":"mod.auth.signed_contract"}}
{"Type":"eos","Object":""}
{"Type":"mod.user.swarm_state_ref","Object":{"ID":"data1...","Kind":"mod.user.signed_approval"}}
```
