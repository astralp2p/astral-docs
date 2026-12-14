# mod.vfs.read_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission for the actor to read the VFS named by `VFSID`, at the path `Path`. [`vfs.ls`](../ops/vfs.ls.md), [`vfs.stat`](../ops/vfs.stat.md), [`vfs.statfs`](../ops/vfs.statfs.md) and [`vfs.read`](../ops/vfs.read.md) submit this action before they look up the VFS. An operation answers `not permitted` when the action is denied, and [`vfs.read`](../ops/vfs.read.md) rejects the query instead.

`Path` is the `path` argument of the query, as sent: the operation submits the action before it checks the path. [`vfs.statfs`](../ops/vfs.statfs.md), a [`vfs.ls`](../ops/vfs.ls.md) without `path`, and a read by `Object ID` through [`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md) submit an empty `Path`: an action on the whole VFS.

The action is allowed for the VFS identity itself, and for the node's user, the node and every node of the swarm that holds [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md), which hold it for every VFS. A ManageSwarm holder holds it also at the head of a contract chain. The node's [manager](../../sys/README.md#manager) holds it for every VFS in every node state, on this node alone: a contract the manager signs passes nothing through this rule. The manager holds no [`mod.vfs.write_action`](mod.vfs.write_action.md) by this rule.

Every member of the node's swarm holds it for the node's own VFS, the VFS whose identity is the node, when `Path` is `/swarmstate` or a path under it, so a member reads the node's copy of SwarmState ([user, Synchronisation](../../user/README.md#synchronisation)). The rule is node-local: a member holds it acting as itself, and a contract a member signs passes nothing through it. It allows no other path: `Path` must be `/swarmstate`, or `/swarmstate/` followed by valid names, so an empty path, `/swarmstatex` and `/swarmstate/../x` are refused. A node that is not a member and a node the user expelled are refused, and the rule refuses every node while the node does not yet know the user's expulsions. A member holds no [`mod.vfs.write_action`](mod.vfs.write_action.md) by this rule. Any other identity holds it through a node-local grant or a signed contract. A VFS identity or a root caller that signs a contract for the action is honoured at every level of a contract chain, once the node has indexed the contract. A contract issued on this node is indexed when it is issued. When the built-in rules refuse an actor and the VFS names an [evaluator](../README.md#evaluator), the node asks the evaluator before stored contracts are checked, and a yes allows the action. Node-local grants may be checked before or after the evaluator; the outcome is the same. The evaluator is asked once per level of a contract chain. An actor the evaluator allows to read a VFS may also read its files and the current directories of its folders by ObjectID through [`objects.read`](../../objects/ops/objects.read.md), [`objects.load`](../../objects/ops/objects.load.md), [`objects.contains`](../../objects/ops/objects.contains.md) and [`objects.probe`](../../objects/ops/objects.probe.md), because [`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md) asks this action.

The `Constraints` bundle of a permit holds `identity` objects, and the permit covers exactly the VFSes it lists. A permit without constraints, or with an empty bundle, covers no VFS, and a grant or registration that carries such a permit is refused with `invalid permit: mod.vfs.read_action: requires constraints`. A bundle with a member that is not an `identity`, or whose member is the zero identity, makes the whole permit cover nothing. A permit covers a whole VFS and does not narrow to a folder or a file: no permit reads `Path`.

A permit for this action also allows [`objects.read`](../../objects/ops/objects.read.md), [`objects.load`](../../objects/ops/objects.load.md), [`objects.contains`](../../objects/ops/objects.contains.md) and [`objects.probe`](../../objects/ops/objects.probe.md) of the content of a file and of the current directory of a folder of the listed VFS by `Object ID`. A replaced directory is not covered. See [`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* VFSID (identity) – The VFS identity the actor asks to read.
* Path (string16) – The path the query names in the VFS, as sent. Empty for an action on the whole VFS.

In JSON the embedded action's fields appear directly in the `Object` value, beside `VFSID` and `Path`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.vfs.read_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "VFSID": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Path": "/notes/a.txt"
  }
}
```
