# vfs.touch

Set the modification time of an entry of a VFS to the node's time.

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
* path (string, required) – The file or folder to touch.

The operation sets the `ModTime` of the entry to the node's time. The operation creates nothing and keeps the `CreationTime` of the entry. The root cannot be touched. [`vfs.chtimes`](vfs.chtimes.md) sets a time the caller chooses.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `path` breaks the rules of a path or names the root, `not found` if no entry is at `path`, or `not a folder` if a parent in `path` names a file.
* A [`mod.vfs.entry`](../types/mod.vfs.entry.md) object for the touched entry.

## Examples

```shellsession
$ astral-query vfs.touch -path /notes/a.txt -out json
{"Type":"mod.vfs.entry","Object":{"Flags":0,"ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod","ModTime":"2026-12-21T09:15:42.123456789Z","CreationTime":"2026-11-13T08:30:05.555555555Z","Name":"a.txt"}}
```
