# vfs.mkdir

Create a folder in a VFS, with its missing parent folders.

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
* path (string, required) – The folder to create.

A folder at `path` succeeds and changes nothing. The path `/` names the root, which always exists, and succeeds.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `path` breaks the rules of a path, `already exists` if a file is at `path`, `not a folder` if a parent in `path` names a file, or `no inodes left` if the folders would grow the inodes of the identity above its inode limit.
* An `ack` object if the folder exists.

## Examples

```shellsession
$ astral-query vfs.mkdir -path /notes/drafts -out json
{"Type":"ack","Object":null}
```

In the caller's VFS named `photos`:

```shellsession
$ astral-query vfs.mkdir -name photos -path /2026 -out json
{"Type":"ack","Object":null}
```
