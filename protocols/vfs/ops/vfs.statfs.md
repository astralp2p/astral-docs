# vfs.statfs

Answer the facts about one VFS: its root, its own usage and inodes, and the usage and the limits of its identity, so the caller sees the room the identity has left ([Limits](../README.md#limits)).

## Authorization

Asks [`mod.vfs.read_action`](../types/mod.vfs.read_action.md)`{VFSID, Name}` before it looks up the VFS. If no row passes and the [evaluator](../README.md#evaluator) of the VFS identity does not answer yes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor` holds [`SwarmTrustedMemberRole`](../../user/types/mod.user.swarm_trusted_member_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity) – The VFS to describe. Defaults to the caller.
* name (string8) – The name of the VFS. Defaults to `default`.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), or `no vfses left` if the call would create one above the VFS limit.
* A [`mod.vfs.info`](../types/mod.vfs.info.md) object for the VFS.

## Examples

```shellsession
$ astral-query vfs.statfs -out json
{"Type":"mod.vfs.info","Object":{"Evaluator":"astral://0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c:vfs.authorize","InodeLimit":1000000,"Inodes":1,"Name":"default","Quota":1073741824,"Root":"data1fysiashf4okmwa1g9o54m3h41m1i6xgjt39as4ws39q5hfyxuo8iq","Usage":6,"VFS":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","VFSCount":1,"VFSInodes":1,"VFSLimit":16,"VFSUsage":6}}
```
