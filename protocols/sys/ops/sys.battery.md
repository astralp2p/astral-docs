# sys.battery

Return the battery of the device the node runs on, as the
[`sys`](../README.md#device) offering describes it. Local-only — a query from
the network is answered `origin not allowed: network`.

## Authorization

Asks no action: it answers a caller on the device about that device and changes nothing. A query over a link is refused first, with `origin not allowed: network`.

The default [gate](../../apphost/README.md#gate) admits the operation on a `claimed` node, for a session with a token.

## Arguments

* out (string8) – Output format.

## Returned objects

The operation returns one of:
* A [`mod.sys.battery`](../types/mod.sys.battery.md) object.
* An `error_message` object reading `no battery` if the device has no battery.
* An `error_message` object reading `origin not allowed: network` if the query
  arrived over a link.

## Examples

```shellsession
$ astral-query sys.battery -out json
{"Type":"mod.sys.battery","Object":{"Level":80,"State":"discharging"}}
```

A device without a battery:

```shellsession
$ astral-query sys.battery -out json
{"Type":"error_message","Object":"no battery"}
```
