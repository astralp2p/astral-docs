# mod.vfs.add_watch

A request to a [`vfs.watch`](../ops/vfs.watch.md) query to watch an entry. The answer is a [`mod.vfs.watch_descriptor`](mod.vfs.watch_descriptor.md) or an `error_message`.

## Fields

* Path (string16) – The entry to watch. `/` watches the root.
* Mask (uint32) – The events to report, and flags. The bits have the values of Linux inotify(7).

The event bits:

| Bit | Value | Reported when |
|-----|-------|---------------|
| `IN_ACCESS` | `0x00000001` | Never. |
| `IN_MODIFY` | `0x00000002` | The content of a file was written. |
| `IN_ATTRIB` | `0x00000004` | The `ModTime` of an entry was set. |
| `IN_CLOSE_WRITE` | `0x00000008` | A write of a file completed. |
| `IN_CLOSE_NOWRITE` | `0x00000010` | Never. |
| `IN_OPEN` | `0x00000020` | Never. |
| `IN_MOVED_FROM` | `0x00000040` | A child left the watched folder, or its old name in it. |
| `IN_MOVED_TO` | `0x00000080` | A child entered the watched folder, or got a new name in it. |
| `IN_CREATE` | `0x00000100` | A child was created in the watched folder. |
| `IN_DELETE` | `0x00000200` | A child was removed from the watched folder. |
| `IN_DELETE_SELF` | `0x00000400` | The watched entry was removed. |
| `IN_MOVE_SELF` | `0x00000800` | The watched entry was moved or renamed. |

The flags:

| Flag | Value | Meaning |
|------|-------|---------|
| `IN_ONLYDIR` | `0x01000000` | Refuse the watch unless the path names a folder. |
| `IN_DONT_FOLLOW` | `0x02000000` | No effect. |
| `IN_EXCL_UNLINK` | `0x04000000` | No effect. |
| `IN_MASK_CREATE` | `0x10000000` | Refuse the watch if the query already watches the entry. |
| `IN_MASK_ADD` | `0x20000000` | Add the mask to the watch on the entry instead of replacing its mask. |
| `IN_ONESHOT` | `0x80000000` | Remove the watch after its first event. |

A mask with no event bit, with a bit neither table lists, or with both `IN_MASK_ADD` and `IN_MASK_CREATE` is refused with `invalid mask`.

## Example

```json
{
  "Type": "mod.vfs.add_watch",
  "Object": {
    "Path": "/conf",
    "Mask": 264
  }
}
```
