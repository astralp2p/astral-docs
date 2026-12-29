# mod.sys.hardware

The processing capacity and the memory of the device a node runs on.
An attachment of the [`sys`](../README.md#device) offering. [`sys.device`](../ops/sys.device.md) returns it too.

## Fields

* CPUCores (uint16) – The number of logical CPUs.
* MemoryTotal (uint64) – The total RAM in bytes. `0` is unknown.

## Example

```json
{
  "Type": "mod.sys.hardware",
  "Object": {
    "CPUCores": 8,
    "MemoryTotal": 16777216000
  }
}
```
