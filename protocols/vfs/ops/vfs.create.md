# vfs.create

Create a VFS of an identity under a name, with an empty root folder.

## Authorization

When the caller is the VFS identity, asks [`mod.apphost.hosted_identity_role`](../../apphost/types/mod.apphost.hosted_identity_role.md)`{}`, and a holder passes, also over a [`Link`](../../../core-definitions/link.md). Otherwise asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID, Name}` before it creates the VFS. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a `Link` gets `error_message` `not permitted` before that second check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| apphost | `actor == VFSID` && `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The VFS identity. Any non-zero identity is accepted, the identity of the node included.
* name (string8) – The name of the new VFS. Defaults to `default`.

A VFS of that identity and that name that exists succeeds, counts nothing and changes nothing. The other VFSes of the identity are left alone. An identity may hold VFSes under different names up to its VFS limit, `16` by default, with `default` counted ([Limits](../README.md#limits)). When the identity already holds as many VFSes as its VFS limit, the operation answers `no vfses left` and creates nothing. It counts the VFSes of the identity and creates the new one in one transaction. The new VFS has no limits of its own: it draws on the byte limit and the inode limit of its identity, together with the other VFSes of the identity. The new VFS has no [evaluator](../README.md#evaluator) of its own: the evaluator of its identity answers for it, as for the other VFSes of the identity, and the operation leaves that evaluator as it is. [`vfs.set_evaluator`](vfs.set_evaluator.md) sets the evaluator of the identity. An identity that holds the hosted identity role needs this operation only to create a VFS it does not use yet: its first read or write of its own VFS creates it ([Creation](../README.md#creation)). A VFS under a new name gives the identity no more room. A VFS for a keypair of its own is created by chaining operations: [`secp256k1.new`](../../secp256k1/ops/secp256k1.new.md) answers a private key, [`objects.store`](../../objects/ops/objects.store.md) stores it, the caller takes the identity of the key, and this operation creates a VFS of that identity.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, the query comes from the network and does not create a VFS of the caller, or `vfs` is the zero identity.
* An `error_message` object reading `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names).
* An `error_message` object reading `no vfses left` if the identity has no VFS of that name and already holds as many VFSes as its VFS limit.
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

A VFS under a new name, when the identity already holds as many VFSes as its VFS limit:

```shellsession
$ astral-query vfs.create -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -name music -out json
{"Type":"error_message","Object":"no vfses left"}
```
