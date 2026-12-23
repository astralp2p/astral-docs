# mod.vfs.ref

The identity and the name of one VFS. A clause for [`mod.vfs.read_action`](mod.vfs.read_action.md) or [`mod.vfs.write_action`](mod.vfs.write_action.md) carries it in its `Constraints` bundle to cover that one VFS. An `identity` in the same bundle covers every VFS of that identity, whatever its name. No `vfs` operation sends or answers it.

A `mod.vfs.ref` covers an action when its `VFS` is the action's `VFSID` and its `Name` is the action's `Name`, byte for byte. It covers no other VFS of the same identity. A ref whose `VFS` is the zero identity, or whose `Name` is empty or breaks the rules of a [name](../README.md#names), makes the whole bundle cover nothing. The VFS that an operation uses when it is given no `name` is named `default`, so a ref to it names `default`: an empty `Name` does not stand for it. A ref covers a whole VFS and does not narrow to a folder or a file. [`mod.vfs.manage_action`](mod.vfs.manage_action.md) takes no constraints, so a ref never narrows it.

## Fields

* VFS (identity) – The VFS identity.
* Name (string8) – The name of the VFS.

## Example

```json
{
  "Type": "mod.vfs.ref",
  "Object": {
    "VFS": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
    "Name": "photos"
  }
}
```

A clause that covers the read of the VFS `photos` of that identity, and of no other VFS of it:

```json
{
  "Type": "mod.auth.clause",
  "Object": {
    "Type": "mod.vfs.read_action",
    "Constraints": [
      {
        "Type": "mod.vfs.ref",
        "Object": {
          "VFS": "02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f",
          "Name": "photos"
        }
      }
    ],
    "Delegation": 0
  }
}
```
