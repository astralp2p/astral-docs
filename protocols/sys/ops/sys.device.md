# sys.device

Stream the facts about the device the node runs on. The facts are the
attachments of the [`sys`](../README.md#device) offering, in the same order.
Local-only — a query from the network is answered
`origin not allowed: network`.

## Authorization

Asks no action: it answers a caller on the device about that device and changes nothing. A query over a link is refused first, with `origin not allowed: network`.

The default [gate](../../apphost/README.md#gate) admits the operation on a `claimed` node, for a session with a token.

## Arguments

* out (string8) – Output format.

## Returned objects

The operation returns one of:
* One object per fact that [Device](../README.md#device) lists as present, then
  an `eos` object terminating the stream. A missing
  [`mod.sys.battery`](../types/mod.sys.battery.md) means the device has no battery.
* An `error_message` object reading `origin not allowed: network` if the query
  arrived over a link.

A later version can add facts. A reader skips a type it does not know.

## Examples

```shellsession
$ astral-query sys.device -out json
{"Type":"mod.sys.device_class","Object":{"Class":"desktop"}}
{"Type":"mod.sys.device_os","Object":{"OS":"linux"}}
{"Type":"mod.sys.device_arch","Object":{"Arch":"amd64"}}
{"Type":"mod.sys.os_version","Object":{"Version":"Ubuntu 24.04.1 LTS"}}
{"Type":"mod.sys.hardware","Object":{"CPUCores":8,"MemoryTotal":16777216000}}
{"Type":"mod.sys.power_source","Object":{"Source":"battery"}}
{"Type":"mod.sys.battery","Object":{"Level":80,"State":"discharging"}}
{"Type":"mod.sys.astrald_version","Object":{"Version":"v0-alpha1-1749-g18bdb38e"}}
{"Type":"eos","Object":null}
```
