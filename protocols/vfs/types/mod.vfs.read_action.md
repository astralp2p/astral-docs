# mod.vfs.read_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission for the actor to read the VFS named by `VFSID`. [`vfs.ls`](../ops/vfs.ls.md), [`vfs.stat`](../ops/vfs.stat.md), [`vfs.statfs`](../ops/vfs.statfs.md) and [`vfs.read`](../ops/vfs.read.md) submit this action before they look up the VFS. An operation answers `not permitted` when the action is denied, and [`vfs.read`](../ops/vfs.read.md) rejects the query instead.

The action is allowed for the VFS identity itself and for the node's user and the node, which hold it for every VFS. The node's [manager](../../sys/README.md#manager) holds it for every VFS in every node state, on this node alone: a contract the manager signs passes nothing through this rule. The manager holds no [`mod.vfs.write_action`](mod.vfs.write_action.md) by this rule. Any other identity holds it through a node-local grant or a signed contract. A VFS identity or a root caller that signs a contract for the action is honoured at every level of a contract chain, once the node has indexed the contract. A contract issued on this node is indexed when it is issued. When these rules refuse the caller of an operation and the VFS names an [evaluator](../README.md#evaluator), the operation asks the evaluator once, about its caller, and a yes allows the action. The evaluator is never asked while a contract chain is walked, so a contract passes on no right that only the evaluator grants. An actor the evaluator allows to read a VFS, for an action with an empty `Path`, may also read its files and the current directories of its folders by ObjectID through [`objects.read`](../../objects/ops/objects.read.md), [`objects.load`](../../objects/ops/objects.load.md), [`objects.contains`](../../objects/ops/objects.contains.md) and [`objects.probe`](../../objects/ops/objects.probe.md), because [`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md) asks this action.

The `Constraints` bundle of a permit holds `identity` objects, and the permit covers exactly the VFSes it lists. A permit without constraints, or with an empty bundle, covers no VFS, and a grant or registration that carries such a permit is refused with `invalid permit: mod.vfs.read_action: requires constraints`. A bundle with a member that is not an `identity`, or whose member is the zero identity, makes the whole permit cover nothing. A permit covers a whole VFS and does not narrow to a folder or a file.

A permit for this action also allows [`objects.read`](../../objects/ops/objects.read.md), [`objects.load`](../../objects/ops/objects.load.md), [`objects.contains`](../../objects/ops/objects.contains.md) and [`objects.probe`](../../objects/ops/objects.probe.md) of the content of a file and of the current directory of a folder of the listed VFS by `Object ID`. A replaced directory is not covered. See [`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* VFSID (identity) – The VFS identity the actor asks to read.
* Path (string16) – The path the operation names in the VFS, as sent. [`vfs.ls`](../ops/vfs.ls.md) names `/` when it is given no path. The path is empty for [`vfs.statfs`](../ops/vfs.statfs.md) and for a read by `Object ID`. A permit does not read it; an [evaluator](../README.md#evaluator) may.

In JSON the embedded action's fields appear directly in the `Object` value, beside `VFSID` and `Path`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.vfs.read_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "VFSID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Path": "/notes/today.txt"
  }
}
```
