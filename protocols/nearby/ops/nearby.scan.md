# nearby.scan

Broadcasts a [`mod.nearby.scan_message`](../types/mod.nearby.scan_message.md) on every local IPv4 subnet, asking the nodes there to broadcast their status. Each node in mode `1` (Visible) or `2` (Stealth) answers on the subnet the scan came from, at once or at the end of its 2-second reply window. The op answers before any reply arrives; [`nearby.list`](nearby.list.md) shows the statuses received. In mode `0` (Silent) the node sends nothing and answers `ack`.

## Authorization

Asks [`mod.nearby.broadcast_action`](../types/mod.nearby.broadcast_action.md)`{}` before it sends the scan. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nearby | `actor == Node` |

## Arguments

* out (string, optional) – Output encoding format. Defaults to the channel default.

## Returned objects

The operation returns one of:
* An `error_message` object if the scan fails.
* An `ack` object on success, and in mode `0` (Silent).

## Examples

```shellsession
$ astral-query nearby.scan -out json
{"Type":"ack","Object":null}
```
