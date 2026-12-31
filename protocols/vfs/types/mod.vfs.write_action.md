# mod.vfs.write_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to change the VFS named by `VFSID` and `Name`. A contract may carry it, and an app may request it, but a clause grants only when a chain root answers it for the issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). The user alone approves an app's request for it, for the VFSes the clause names. No chain root answers the action for a swarm manager that approves. The approver asks the action without a VFS, so neither the [VFS owner](mod.vfs.owner_role.md) role nor a contract that names a VFS answers it. [`vfs.write`](../ops/vfs.write.md), [`vfs.mkdir`](../ops/vfs.mkdir.md), [`vfs.move`](../ops/vfs.move.md), [`vfs.remove`](../ops/vfs.remove.md), [`vfs.touch`](../ops/vfs.touch.md) and [`vfs.chtimes`](../ops/vfs.chtimes.md) submit this action before they look up the VFS. An operation answers `not permitted` when the action is denied.

The action does not imply [`mod.vfs.read_action`](mod.vfs.read_action.md). A caller that reads and changes a VFS holds both.

The action is allowed for a holder of the [VFS owner](mod.vfs.owner_role.md) role for each VFS of its own identity, whatever its name, and for the node's user and the node, which hold it for every VFS. Any other identity holds it through a chain of signed contracts that carry it. The first issuer of the chain is an identity that a chain root answers for: the user, for any VFS, or a holder of the VFS owner role, for its own VFSes. The node's row answers for the direct caller alone. A contract of the node, of a swarm manager or of a swarm trusted member that carries a write of another identity's VFS grants nothing by itself. It grants the write only when such a chain lent the write to its issuer, and the `Delegation` of each contract in the chain covers the hops below it. When these rules refuse the caller of an operation and the VFS names an [evaluator](../README.md#evaluator), the operation asks the evaluator once, about its caller, and a yes allows the action. The evaluator is never asked while a contract chain is walked, so a contract passes on no right that only the evaluator grants.

The `Constraints` bundle of a clause holds `identity` and [`mod.vfs.ref`](mod.vfs.ref.md) objects, and the clause covers exactly the VFSes they name. An `identity` covers every VFS of that identity, whatever its name. A `mod.vfs.ref` covers the one VFS whose identity is its `VFS` and whose name is its `Name`, and no other VFS of that identity. A clause without constraints, or with an empty bundle, covers no VFS, and a grant or registration that carries such a clause is refused with `invalid clause: mod.vfs.write_action: requires constraints`. A bundle with a member that is neither a non-zero `identity` nor a `mod.vfs.ref` with a non-zero `VFS` and a valid [name](../README.md#names) makes the whole clause cover nothing. A clause covers a whole VFS and does not narrow to a folder or a file.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* VFSID (identity) – The VFS identity the actor asks to change.
* Name (string8) – The name of the VFS. An operation given no `name` asks with `default`, and otherwise with the name as sent: authorization runs before the name is checked, so the name may break the rules ([vfs, Names](../README.md#names)). An empty `Name` never stands for `default`.
* Path (string16) – The path the operation names in the VFS, as sent. [`vfs.move`](../ops/vfs.move.md) submits one action for its source and one for its target, and needs both. A clause does not read the path; an [evaluator](../README.md#evaluator) may.

In JSON the embedded check's fields appear directly in the `Object` value, beside `VFSID`, `Name` and `Path`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.vfs.write_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "VFSID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Name": "default",
    "Path": "/notes/today.txt"
  }
}
```
