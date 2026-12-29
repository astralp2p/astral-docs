# mod.sys.device_class

The class of device the astrald build of a node is made for.
An attachment of the [`sys`](../README.md#device) offering. [`sys.device`](../ops/sys.device.md) returns it too.

## Fields

* Class (string8) – `mobile`, `desktop`, `server`, `tv`, `embedded` or `unknown`. `unknown` when the build sets no class.

## Example

```json
{
  "Type": "mod.sys.device_class",
  "Object": {
    "Class": "desktop"
  }
}
```
