# mod.sys.device_arch

The CPU architecture of the device a node runs on.
An attachment of the [`sys`](../README.md#device) offering. [`sys.device`](../ops/sys.device.md) returns it too.

## Fields

* Arch (string8) – The architecture, as Go's `GOARCH` names it: `amd64`, `arm64`, `arm`, `386`, `riscv64` and others.

## Example

```json
{
  "Type": "mod.sys.device_arch",
  "Object": {
    "Arch": "amd64"
  }
}
```
