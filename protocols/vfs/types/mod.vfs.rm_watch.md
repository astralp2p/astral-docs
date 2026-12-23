# mod.vfs.rm_watch

A request to a [`vfs.watch`](../ops/vfs.watch.md) query to remove a watch. The answer is an `ack` after the `IN_IGNORED` event of the watch, or an `error_message`.

## Fields

* WD (int32) – The watch to remove, as [`mod.vfs.watch_descriptor`](mod.vfs.watch_descriptor.md) answered it.

## Example

```json
{
  "Type": "mod.vfs.rm_watch",
  "Object": {
    "WD": 1
  }
}
```
