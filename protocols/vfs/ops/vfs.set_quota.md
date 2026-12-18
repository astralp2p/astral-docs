# vfs.set_quota

Set the byte limit and the inode limit of a VFS.

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID}` before it sets the limits. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The VFS to change.
* bytes (uint64) – The byte limit. Defaults to 0, which means no limit.
* inodes (uint64) – The inode limit. Defaults to 0, which means no limit.

The operation sets both limits, so an omitted argument removes that limit. A limit below the current usage is accepted. It refuses further growth and removes nothing. A limit above `9223372036854775807` is stored as `9223372036854775807`.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network or the caller is not authorized, or `no such vfs` if the identity has no VFS.
* An `ack` object if the limits were set.

## Examples

```shellsession
$ astral-query vfs.set_quota -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -bytes 2147483648 -inodes 5000 -out json
{"Type":"ack","Object":null}
```
