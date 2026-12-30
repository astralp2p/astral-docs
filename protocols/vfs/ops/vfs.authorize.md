# vfs.authorize

Decide whether the actor of one action may read or write a VFS. This is the default op of an [evaluator](../README.md#evaluator): an app that is the evaluator of its identity serves it for every VFS of the identity, and the node serves it for the node's own VFS `swarmstate` ([The node's own VFS](../README.md#the-nodes-own-vfs)). The node puts the question to the evaluator of the VFS identity when its own rules refuse the caller of a read or write operation.

It reads one [`mod.vfs.read_action`](../types/mod.vfs.read_action.md) whose `VFSID` is the node and whose `Name` is `swarmstate`, and answers `ack` when the user module allows its actor to read its `Path` ([user, SwarmState files](../../user/README.md#swarmstate-files)). It answers an `error_message` reading `not permitted` for any other action, any other VFS, the node's VFSes of any other name, `default` among them, included, and any other path.

## Authorization

Asks [`mod.vfs.read_action`](../types/mod.vfs.read_action.md)`{VFSID, Name, Path}` for the node, on the node's VFS `swarmstate` with the received `Path`, before it stats that path to find the file's `ObjectID`. Then asks [`mod.user.see_swarm_action`](../../user/types/mod.user.see_swarm_action.md)`{EntryID}` for the actor of the received action, through the user module, before it answers `ack`; it sets `EntryID` only for an entry file `/<kind>/<id>`. If no row passes the second check, it returns `error_message` `not permitted`. Only the node may call it; a query from any other caller is rejected.

**[`mod.vfs.read_action`](../types/mod.vfs.read_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor` holds [`SwarmTrustedMemberRole`](../../user/types/mod.user.swarm_trusted_member_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

**[`mod.user.see_swarm_action`](../../user/types/mod.user.see_swarm_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – One `mod.vfs.read_action` or `mod.vfs.write_action`.

## Returned objects

The operation returns one of:
* An `ack` object if the action is allowed.
* An `error_message` reading `not permitted` if it is not.

## Examples

The question the node puts to itself about a member that reads an entry file:

```shellsession
$ astral-query 03c8...:vfs.authorize -in json -out json
{"Type":"mod.vfs.read_action","Object":{"Nonce":"a1b2c3d4e5f60718","ActorID":"02ab...","VFSID":"03c8...","Name":"swarmstate","Path":"/mod.auth.signed_contract/data1..."}}
{"Type":"ack","Object":null}
```
