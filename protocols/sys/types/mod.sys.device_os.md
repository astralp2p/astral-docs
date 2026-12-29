# mod.sys.device_os

The operating system family of the device a node runs on.
An attachment of the [`sys`](../README.md#device) offering. [`sys.device`](../ops/sys.device.md) returns it too.

## Fields

* OS (string8) – The family, as Go's `GOOS` names it: `linux`, `darwin`, `windows`, `android`, `ios`, `freebsd` and others.

## Example

```json
{
  "Type": "mod.sys.device_os",
  "Object": {
    "OS": "linux"
  }
}
```
