# mod.vfs.watch_event

One change that a watch of [`vfs.watch`](../ops/vfs.watch.md) reports.

## Fields

* WD (int32) – The watch, as [`mod.vfs.watch_descriptor`](mod.vfs.watch_descriptor.md) answered it. `-1` for `IN_Q_OVERFLOW`.
* Mask (uint32) – One event bit, and `IN_ISDIR` when the event is about a folder.
* Cookie (uint32) – The same non-zero value on the `IN_MOVED_FROM` and the `IN_MOVED_TO` of one move, and `0` on every other event.
* Name (string8) – The name of the child, when a watched folder reports a child. Empty when the event is about the watched entry itself.
* ID (object_id.sha256) – The `Object ID` of the content of a file after the change. The zero `Object ID` for a folder, and on `IN_DELETE`, `IN_DELETE_SELF`, `IN_IGNORED` and `IN_Q_OVERFLOW`. The `ID` of an empty file is the `Object ID` of the empty content, which is not zero.

The bits have the values of Linux inotify(7). [`mod.vfs.add_watch`](mod.vfs.add_watch.md) lists the bits a watch selects. These bits are set in an event only, whatever the mask of the watch:

| Bit | Value | Meaning |
|-----|-------|---------|
| `IN_Q_OVERFLOW` | `0x00004000` | Events were dropped. |
| `IN_IGNORED` | `0x00008000` | The watch is gone: `rm_watch` or `IN_ONESHOT` removed it, or its entry was removed. |
| `IN_ISDIR` | `0x40000000` | The event is about a folder. Never set on `IN_DELETE_SELF` and `IN_MOVE_SELF`, as on Linux. |

## Example

```json
{
  "Type": "mod.vfs.watch_event",
  "Object": {
    "WD": 1,
    "Mask": 8,
    "Cookie": 0,
    "Name": "mode",
    "ID": "data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod"
  }
}
```
