# mod.vfs.read_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to read the VFS named by `VFSID` and `Name`. A contract may carry it, and an app may request it, when the approver roots it ([auth, Chain roots](../../auth/README.md#chain-roots)). [`vfs.ls`](../ops/vfs.ls.md), [`vfs.stat`](../ops/vfs.stat.md), [`vfs.statfs`](../ops/vfs.statfs.md), [`vfs.read`](../ops/vfs.read.md) and [`vfs.watch`](../ops/vfs.watch.md) submit this action before they look up the VFS. An operation answers `not permitted` when the action is denied, and [`vfs.read`](../ops/vfs.read.md) rejects the query instead.

The action is allowed for a holder of the [VFS owner](mod.vfs.owner_role.md) role for each VFS of its own identity, whatever its name, and for the node's user and the node, which hold it for every VFS. The node's [manager](../../sys/README.md#manager) holds it for every VFS in every node state, on this node alone, and as itself the manager holds no [`mod.vfs.write_action`](mod.vfs.write_action.md); a query it routes as the node holds the node's write. A [swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md), and so a swarm manager, holds it for every VFS. Any other identity holds it through a signed contract that carries it, issued by an identity that holds it through a chain root: the VFS owner role, for the issuer's own VFSes, or the swarm trusted member role, for any VFS. The user passes the read down through its row for the trusted member role. The manager's own row, the user's row and the node's row answer for the direct caller alone and pass nothing down: a contract of the user grants a read through its trusted member role, and a contract of the node grants a read of its own VFSes through the owner role, and of any VFS once the node holds the trusted member role. The chain ends when the issuer loses the role. When these rules refuse the caller of an operation and the VFS names an [evaluator](../README.md#evaluator), the operation asks the evaluator once, about its caller, and a yes allows the action. The evaluator is never asked while a contract chain is walked, so a contract passes on no right that only the evaluator grants.

The `Constraints` bundle of a clause holds `identity` and [`mod.vfs.ref`](mod.vfs.ref.md) objects, and the clause covers exactly the VFSes they name. An `identity` covers every VFS of that identity, whatever its name. A `mod.vfs.ref` covers the one VFS whose identity is its `VFS` and whose name is its `Name`, and no other VFS of that identity. A clause without constraints, or with an empty bundle, covers no VFS, and a grant or registration that carries such a clause is refused with `invalid clause: mod.vfs.read_action: requires constraints`. A bundle with a member that is neither a non-zero `identity` nor a `mod.vfs.ref` with a non-zero `VFS` and a valid [name](../README.md#names) makes the whole clause cover nothing. A clause covers a whole VFS and does not narrow to a folder or a file.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* VFSID (identity) – The VFS identity the actor asks to read.
* Name (string8) – The name of the VFS. An operation given no `name` asks with `default`, and otherwise with the name as sent: authorization runs before the name is checked, so the name may break the rules ([vfs, Names](../README.md#names)). An empty `Name` never stands for `default`.
* Path (string16) – The path the operation names in the VFS, as sent. [`vfs.ls`](../ops/vfs.ls.md) names `/` when it is given no path. The path is empty for [`vfs.statfs`](../ops/vfs.statfs.md) and for the opening of [`vfs.watch`](../ops/vfs.watch.md) without a `path`. A clause does not read it; an [evaluator](../README.md#evaluator) may.

In JSON the embedded check's fields appear directly in the `Object` value, beside `VFSID`, `Name` and `Path`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.vfs.read_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "VFSID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Name": "default",
    "Path": "/notes/today.txt"
  }
}
```
