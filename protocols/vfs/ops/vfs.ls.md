# vfs.ls

List the entries of a folder of a VFS in ascending byte order of `Name`.

## Authorization

Asks [`mod.vfs.read_action`](../types/mod.vfs.read_action.md)`{VFSID, Name, Path}` before it looks up the VFS. If no row passes and the [evaluator](../README.md#evaluator) of the VFS identity does not answer yes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor` holds [`SwarmTrustedMemberRole`](../../user/types/mod.user.swarm_trusted_member_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity) – The VFS to list. Defaults to the caller.
* name (string8) – The name of the VFS. Defaults to `default`.
* path (string) – The folder to list. Defaults to `/`.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `path` breaks the rules of a path, `not found` if no entry is at `path`, or `not a folder` if `path`, or a parent in it, names a file. An `error_message` ends the stream and follows any entries already sent.
* A [`mod.vfs.entry`](../types/mod.vfs.entry.md) object for each entry of the folder. The `ID` of a folder entry is the `Object ID` of its [`mod.vfs.directory`](../types/mod.vfs.directory.md).
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query vfs.ls -path /notes -out json
{"Type":"mod.vfs.entry","Object":{"Flags":0,"ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod","ModTime":"2026-11-13T09:12:44.123456789Z","CreationTime":"2026-11-13T08:30:05.555555555Z","Name":"a.txt"}}
{"Type":"mod.vfs.entry","Object":{"Flags":1,"ID":"data1btxfr8wffpn5rcb9utccgibhbytcxc75qo4zb16nytpzfxrfybo1n","ModTime":"2026-11-13T09:10:02.987654321Z","CreationTime":"2026-11-13T08:30:05.555555555Z","Name":"drafts"}}
{"Type":"eos","Object":null}
```
