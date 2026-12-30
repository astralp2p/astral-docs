# vfs.move

Move or rename an entry of a VFS.

## Authorization

Asks [`mod.vfs.write_action`](../types/mod.vfs.write_action.md)`{VFSID, Name, Path}` twice, first with `from` as `Path` and then with `to`, before it moves the entry; the first check comes before it looks up the VFS. If no row passes a check and the [evaluator](../README.md#evaluator) of the VFS identity does not answer yes to it, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser`, [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |

## Arguments

* vfs (identity) – The VFS to change. Defaults to the caller.
* name (string8) – The name of the VFS. Defaults to `default`.
* from (string, required) – The entry to move.
* to (string, required) – The new path of the entry.

The missing parent folders of `to` are created. The moved entry keeps its `ModTime` and its `CreationTime`, and both parent folders get the node's time. The root cannot be moved, and nothing can be moved onto the root. A folder cannot be moved into itself or beneath itself.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `from` or `to` breaks the rules of a path, names the root, or a folder would move into itself or beneath itself, `not found` if no entry is at `from`, `not a folder` if a parent in `from` or `to` names a file, `already exists` if an entry is at `to`, or `no inodes left` if the folders created for `to` would grow the inodes of the identity above its inode limit.
* A [`mod.vfs.entry`](../types/mod.vfs.entry.md) object for the moved entry at its new path.

## Examples

```shellsession
$ astral-query vfs.move -from /notes/a.txt -to /archive/a.txt -out json
{"Type":"mod.vfs.entry","Object":{"Flags":0,"ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod","ModTime":"2026-11-13T09:12:44.123456789Z","CreationTime":"2026-11-13T08:30:05.555555555Z","Name":"a.txt"}}
```
