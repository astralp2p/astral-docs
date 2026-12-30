# vfs.remove

Remove an entry of a VFS.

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
* path (string, required) – The entry to remove.
* recursive (bool) – When `true`, a folder is removed with everything below it. Defaults to `false`.

The folder that held the entry gets the node's time. The root cannot be removed. The content of a removed file stays in the repository until [`objects.purge`](../../objects/ops/objects.purge.md) deletes it, which it does only when no file of any VFS and no other holder holds it.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `path` breaks the rules of a path or names the root, `not found` if no entry is at `path`, `not a folder` if a parent in `path` names a file, or `folder not empty` if a folder has entries and `recursive` is not set.
* An `ack` object if the entry was removed.

## Examples

```shellsession
$ astral-query vfs.remove -path /notes -recursive true -out json
{"Type":"ack","Object":null}
```
