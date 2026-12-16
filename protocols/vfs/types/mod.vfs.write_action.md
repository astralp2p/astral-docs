# mod.vfs.write_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission for the actor to change the VFS named by `VFSID`. [`vfs.write`](../ops/vfs.write.md), [`vfs.mkdir`](../ops/vfs.mkdir.md), [`vfs.move`](../ops/vfs.move.md), [`vfs.remove`](../ops/vfs.remove.md) and [`vfs.touch`](../ops/vfs.touch.md) submit this action before they look up the VFS. An operation answers `not permitted` when the action is denied.

The action does not imply [`mod.vfs.read_action`](mod.vfs.read_action.md). A caller that reads and changes a VFS holds both.

The action is allowed for the VFS identity itself and for the node's user and the node, which hold it for every VFS. Any other identity holds it through a node-local grant or a signed contract. A VFS identity or a root caller that signs a contract for the action is honoured at every level of a contract chain, once the node has indexed the contract. A contract issued on this node is indexed when it is issued. When these rules refuse the caller of an operation and the VFS names an [evaluator](../README.md#evaluator), the operation asks the evaluator once, about its caller, and a yes allows the action. The evaluator is never asked while a contract chain is walked, so a contract passes on no right that only the evaluator grants.

The `Constraints` bundle of a permit holds `identity` objects, and the permit covers exactly the VFSes it lists. A permit without constraints, or with an empty bundle, covers no VFS, and a grant or registration that carries such a permit is refused with `invalid permit: mod.vfs.write_action: requires constraints`. A bundle with a member that is not an `identity`, or whose member is the zero identity, makes the whole permit cover nothing. A permit covers a whole VFS and does not narrow to a folder or a file.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* VFSID (identity) – The VFS identity the actor asks to change.
* Path (string16) – The path the operation names in the VFS, as sent. [`vfs.move`](../ops/vfs.move.md) submits one action for its source and one for its target, and needs both. A permit does not read the path; an [evaluator](../README.md#evaluator) may.

In JSON the embedded action's fields appear directly in the `Object` value, beside `VFSID` and `Path`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.vfs.write_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "VFSID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Path": "/notes/today.txt"
  }
}
```
