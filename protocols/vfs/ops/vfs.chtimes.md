# vfs.chtimes

Set the modification time of an entry of a VFS to a time the caller chooses.

## Authorization

Asks [`mod.vfs.write_action`](../types/mod.vfs.write_action.md)`{VFSID, Name, Path}` before it looks up the VFS. If no row passes and the [evaluator](../README.md#evaluator) of the VFS identity does not answer yes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser`, [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |

## Arguments

* vfs (identity) – The VFS to change. Defaults to the caller.
* name (string8) – The name of the VFS. Defaults to `default`.
* path (string, required) – The file or folder to change.
* time (time, required) – The new modification time. A time before the Unix epoch, or outside the range the `time` type encodes, is refused.

The operation sets the `ModTime` of the entry only. A VFS entry has no access time. The operation creates nothing and keeps the `CreationTime` of the entry. The root cannot be changed. [`vfs.touch`](vfs.touch.md) sets the `ModTime` to the node's time.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `path` breaks the rules of a path or names the root, `invalid time` if `time` cannot be encoded, `not found` if no entry is at `path`, or `not a folder` if a parent in `path` names a file.
* A [`mod.vfs.entry`](../types/mod.vfs.entry.md) object for the changed entry.

## Examples

```shellsession
$ astral-query vfs.chtimes -path /notes/a.txt -time 2026-01-01T00:00:00Z -out json
{"Type":"mod.vfs.entry","Object":{"Flags":0,"ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod","ModTime":"2026-01-01T00:00:00Z","CreationTime":"2026-11-13T08:30:05.555555555Z","Name":"a.txt"}}
```
