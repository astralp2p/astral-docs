# vfs.create

Create a VFS of an identity under a name, with an empty root folder, the default limits and no evaluator.

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID, Name}` before it creates the VFS. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The VFS identity. Any non-zero identity is accepted, the identity of the node included.
* name (string8) – The name of the new VFS. Defaults to `default`.

A VFS of that identity and that name that exists succeeds and changes nothing, its evaluator included. The other VFSes of the identity are left alone, and an identity may hold any number of VFSes under different names. The new VFS names no [evaluator](../README.md#evaluator); [`vfs.set_evaluator`](vfs.set_evaluator.md) sets one. The new VFS gets the limits from the `byte_limit` and `inode_limit` keys of the module configuration, `1073741824` bytes and `1000000` inodes by default. [`apphost.register`](../../apphost/ops/apphost.register.md) creates the `default` VFS of the app it registers without this operation. No other operation creates a VFS, so an app cannot add a VFS under a new name to escape its limits. A VFS for a keypair of its own is created by chaining operations: [`secp256k1.new`](../../secp256k1/ops/secp256k1.new.md) answers a private key, [`objects.store`](../../objects/ops/objects.store.md) stores it, the caller takes the identity of the key, and this operation creates a VFS of that identity.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network, the caller is not authorized, or `vfs` is the zero identity.
* An `error_message` object reading `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names).
* An `ack` object if the VFS exists.

## Examples

```shellsession
$ astral-query vfs.create -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -out json
{"Type":"ack","Object":null}
```

A second VFS of the same identity, named `photos`:

```shellsession
$ astral-query vfs.create -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -name photos -out json
{"Type":"ack","Object":null}
```
