# mod.vfs.info

The facts about one VFS: its identity, name and root, its own usage, and the usage, the limits and the evaluator of its identity ([vfs, Limits](../README.md#limits)). Two VFSes of one identity have separate facts, told apart by `Name`, and both report the same usage, limits and evaluator of the identity.

## Fields

* VFS (identity) – The VFS identity.
* Name (string8) – The name of the VFS, `default` for the VFS an operation uses when it is given no `name` ([vfs, Names](../README.md#names)).
* Root (object_id.sha256) – The `Object ID` of the root [`mod.vfs.directory`](mod.vfs.directory.md).
* Usage (uint64) – The usage of the identity: the sum of `VFSUsage` over every VFS of the identity. Content that two of its VFSes hold counts in each.
* Quota (uint64) – The byte limit of the identity in effect. `0` means no limit.
* Inodes (uint64) – The inodes of the identity: the sum of `VFSInodes` over every VFS of the identity.
* InodeLimit (uint64) – The inode limit of the identity in effect. `0` means no limit.
* Evaluator (string8) – The endpoint of the [evaluator](../README.md#evaluator) of the identity, of the form `astral://<identity-or-alias>:<op>`, as it was set. The evaluator answers for every VFS of the identity, so every VFS of one identity reports the same endpoint. Empty when the identity names no evaluator.
* VFSUsage (uint64) – The bytes of file content this VFS holds. Each distinct file `Object ID` counts once, and a folder counts no bytes.
* VFSInodes (uint64) – The number of inodes in use in this VFS: one per entry. The root uses no inode.
* VFSCount (uint64) – The number of VFSes of the identity, `default` included.
* VFSLimit (uint64) – The VFS limit of the identity in effect. `0` means no limit.

A limit that [`vfs.set_quota`](../ops/vfs.set_quota.md) never set for the identity is reported with its value from the module configuration. The type reports no free space of the device. `Root`, `VFSUsage` and `VFSInodes` describe one state of the VFS. A change fits when it keeps `Usage` within `Quota` and `Inodes` within `InodeLimit`, and a new VFS fits when `VFSCount` is below `VFSLimit`. A limit of `0` bounds nothing ([vfs, Limits](../README.md#limits)).

In JSON `Root` is the `data1` text form of the `Object ID`.

## Example

The `default` VFS of an identity that holds one more VFS, with the limits of the module configuration:

```json
{
  "Type": "mod.vfs.info",
  "Object": {
    "VFS": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Name": "default",
    "Root": "data1fysiashf4okmwa1g9o54m3h41m1i6xgjt39as4ws39q5hfyxuo8iq",
    "Usage": 1030,
    "Quota": 1073741824,
    "Inodes": 4,
    "InodeLimit": 1000000,
    "Evaluator": "astral://0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c:vfs.authorize",
    "VFSUsage": 6,
    "VFSInodes": 1,
    "VFSCount": 2,
    "VFSLimit": 16
  }
}
```
