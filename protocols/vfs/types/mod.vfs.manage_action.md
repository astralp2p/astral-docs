# mod.vfs.manage_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to administer VFSes of the node. [`vfs.volumes`](../ops/vfs.volumes.md), [`vfs.create`](../ops/vfs.create.md), [`vfs.set_quota`](../ops/vfs.set_quota.md) and [`vfs.set_evaluator`](../ops/vfs.set_evaluator.md) submit this action. Two operations also allow a caller without it: `vfs.create` allows an identity that creates its own VFS and holds [`mod.apphost.hosted_identity_role`](../../apphost/types/mod.apphost.hosted_identity_role.md), and `vfs.set_evaluator` allows the identity it sets. An operation answers `not permitted` when the action is denied.

`VFSID` and `Name` name the VFS the operation acts on. `VFSID` is nil and `Name` is empty for an operation over the whole set of VFSes. `vfs.set_quota` and `vfs.set_evaluator` set `VFSID` and leave `Name` empty, because they set the limits or the evaluator of one identity, which cover every VFS of that identity. A clause for this action takes no constraints, so a [`mod.vfs.ref`](mod.vfs.ref.md) does not narrow it. The node never asks an [evaluator](../README.md#evaluator) about this action, so a query that arrives from the network and needs it is answered `not permitted` whatever the caller holds.

The node's user, the node and the node's [manager](../../sys/README.md#manager) hold this action. On a node without a user, the node and the manager hold it. The manager holds it in every node state, on this node alone. No chain root answers it, so a contract that names it grants nothing ([auth, Chain roots](../../auth/README.md#chain-roots)).

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* VFSID (identity) – The VFS the operation acts on, or for `vfs.set_quota` and `vfs.set_evaluator` the identity whose limits or evaluator it sets; nil for an operation over every VFS.
* Name (string8) – The name of the VFS the operation acts on, `default` when the operation was given no `name`; empty for an operation over every VFS and for `vfs.set_quota` and `vfs.set_evaluator`.

In JSON the embedded check's fields appear directly in the `Object` value, beside `VFSID` and `Name`.

## Example

```json
{
  "Type": "mod.vfs.manage_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "VFSID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Name": "default"
  }
}
```
