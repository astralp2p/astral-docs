# vfs.set_quota

Set the limits of an identity: the byte limit, the inode limit and the VFS limit, which bound all its VFSes together. See [Limits](../README.md#limits).

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID}`, with an empty `Name`, before it sets the limits. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The identity whose limits are set. The zero identity is refused.
* bytes (uint64) – The byte limit: the bytes of file content over all VFSes of the identity. `0` means no limit.
* inodes (uint64) – The inode limit: the inodes in use over all VFSes of the identity. `0` means no limit.
* vfses (uint64) – The VFS limit: the number of VFSes of the identity, `default` included. `0` means no limit.

The operation takes no `name`: the limits bound every VFS of the identity together, and no VFS has limits of its own. Each of `bytes`, `inodes` and `vfses` is optional, and an omitted argument leaves that limit as it is. A limit that was never set keeps following the `byte_limit`, `inode_limit` or `vfs_limit` key of the module configuration, and a limit set before keeps its value. A limit that the operation sets no longer follows the configuration. The identity needs no VFS: the operation succeeds for an identity that has none, and limits set before its first VFS apply to it. A limit below the current usage, inodes or number of VFSes is accepted. It refuses further growth and new VFSes, and it removes nothing. A limit above `9223372036854775807` is stored as `9223372036854775807`.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network, the caller is not authorized, or `vfs` is the zero identity.
* An `ack` object if the limits were set.

## Examples

```shellsession
$ astral-query vfs.set_quota -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -bytes 2147483648 -inodes 5000 -out json
{"Type":"ack","Object":null}
```

Raise the VFS limit of the same identity to 32. Its byte limit and its inode limit stay as they were:

```shellsession
$ astral-query vfs.set_quota -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -vfses 32 -out json
{"Type":"ack","Object":null}
```
