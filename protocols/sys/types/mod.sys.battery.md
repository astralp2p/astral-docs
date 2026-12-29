# mod.sys.battery

The battery of the device a node runs on. A device with several batteries
reports them as one.
An attachment of the [`sys`](../README.md#device) offering. [`sys.battery`](../ops/sys.battery.md) and
[`sys.device`](../ops/sys.device.md) return it too.

## Fields

* Level (uint8) – The charge in percent, 0 to 100, rounded down to a multiple of 5.
* State (string8) – `charging`, `discharging`, `full`, `not_charging` or `unknown`.

## Example

```json
{
  "Type": "mod.sys.battery",
  "Object": {
    "Level": 80,
    "State": "charging"
  }
}
```
