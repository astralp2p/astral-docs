# mod.sys.power_source

Where the device a node runs on draws power.
An attachment of the [`sys`](../README.md#device) offering.

## Fields

* Source (string8) – `external`, `battery` or `unknown`. A device without a battery reads `external`.

## Example

```json
{
  "Type": "mod.sys.power_source",
  "Object": {
    "Source": "external"
  }
}
```
