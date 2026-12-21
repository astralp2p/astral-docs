# vfs.set_quota

Set the byte limit and the inode limit of a VFS.

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID, Name}` before it sets the limits. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The VFS to change.
* name (string8) – The name of the VFS. Defaults to `default`.
* bytes (uint64) – The byte limit. Defaults to 0, which means no limit.
* inodes (uint64) – The inode limit. Defaults to 0, which means no limit.

The operation sets the limits of the one VFS that `vfs` and `name` name; the other VFSes of the identity keep theirs. The cap of the identity over all its VFSes is set by [`vfs.set_identity_quota`](vfs.set_identity_quota.md), and a change must fit both ([Limits](../README.md#limits)). It sets both limits, so an omitted argument removes that limit. A limit below the current usage is accepted. It refuses further growth and removes nothing. A limit above `9223372036854775807` is stored as `9223372036854775807`.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network or the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), or `no such vfs` if the identity has no VFS of that name.
* An `ack` object if the limits were set.

## Examples

```shellsession
$ astral-query vfs.set_quota -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -bytes 2147483648 -inodes 5000 -out json
{"Type":"ack","Object":null}
```
