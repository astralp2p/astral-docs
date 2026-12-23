# mod.vfs.watch_descriptor

The answer of a [`vfs.watch`](../ops/vfs.watch.md) query to a [`mod.vfs.add_watch`](mod.vfs.add_watch.md).

## Fields

* WD (int32) – The watch that was added or changed. It names the watch in this query only.

## Example

```json
{
  "Type": "mod.vfs.watch_descriptor",
  "Object": {
    "WD": 1
  }
}
```
