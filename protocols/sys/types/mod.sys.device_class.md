# mod.sys.device_class

The physical form of the device a node runs on.
An attachment of the [`sys`](../README.md#device) offering.

## Fields

* Class (string8) – `phone`, `tablet`, `laptop`, `desktop`, `server`, `tv`, `embedded` or `unknown`.

## Example

```json
{
  "Type": "mod.sys.device_class",
  "Object": {
    "Class": "laptop"
  }
}
```
