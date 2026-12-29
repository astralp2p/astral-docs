# mod.sys.os_version

The operating system release of the device a node runs on.
An attachment of the [`sys`](../README.md#device) offering. [`sys.device`](../ops/sys.device.md) returns it too.

## Fields

* Version (string8) – The release, as the system names it. Free text.

## Example

```json
{
  "Type": "mod.sys.os_version",
  "Object": {
    "Version": "Ubuntu 24.04.1 LTS"
  }
}
```
