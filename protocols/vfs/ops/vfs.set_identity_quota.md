# vfs.set_identity_quota

Set the byte cap and the inode cap of an identity: the bound on all its VFSes together. See [Limits](../README.md#limits).

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID}`, with an empty `Name`, before it sets the caps. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The identity whose cap is set. The zero identity is refused.
* bytes (uint64) – The byte cap. Defaults to 0, which means no cap.
* inodes (uint64) – The inode cap. Defaults to 0, which means no cap.

The operation takes no `name`: the cap bounds every VFS of the identity together. The usage it bounds is the sum of `Usage`, and the sum of `Inodes`, over the VFSes of the identity, so content that two of them hold counts in each. The operation sets both caps, so an omitted argument removes that cap. The identity needs no VFS: the operation succeeds for an identity that has none, and a cap set before its first VFS applies to it. A cap below the current usage is accepted. It refuses further growth and removes nothing. A cap above `9223372036854775807` is stored as `9223372036854775807`. The cap does not replace the limits of each VFS, which [`vfs.set_quota`](vfs.set_quota.md) sets: a change must fit both.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network, the caller is not authorized, or `vfs` is the zero identity.
* An `ack` object if the caps were set.

## Examples

```shellsession
$ astral-query vfs.set_identity_quota -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -bytes 4294967296 -inodes 20000 -out json
{"Type":"ack","Object":null}
```
