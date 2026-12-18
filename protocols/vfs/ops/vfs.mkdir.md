# vfs.mkdir

Create a folder in a VFS, with its missing parent folders.

## Authorization

Asks [`mod.vfs.write_action`](../types/mod.vfs.write_action.md)`{VFSID, Path}` before it looks up the VFS. If no row passes and the VFS's [evaluator](../README.md#evaluator) does not answer yes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |

## Arguments

* vfs (identity) – The VFS to change. Defaults to the caller.
* path (string, required) – The folder to create.

A folder at `path` succeeds and changes nothing. The path `/` names the root, which always exists, and succeeds.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `no such vfs` if the identity has no VFS, `invalid path` if `path` breaks the rules of a path, `already exists` if a file is at `path`, `not a folder` if a parent in `path` names a file, or `no inodes left` if the folders would exceed the inode limit of the VFS.
* An `ack` object if the folder exists.

## Examples

```shellsession
$ astral-query vfs.mkdir -path /notes/drafts -out json
{"Type":"ack","Object":null}
```
