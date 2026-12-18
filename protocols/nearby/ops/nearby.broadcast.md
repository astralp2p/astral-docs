# nearby.broadcast

Triggers an immediate broadcast of the local node's status to nearby peers. The op is a no-op when the module is in silent mode. A node without an active contract acts in visible mode unless its stored mode is silent ([mod.nearby.mode](../types/mod.nearby.mode.md)).

## Authorization

Asks [`mod.nearby.broadcast_action`](../types/mod.nearby.broadcast_action.md)`{}` before it broadcasts the status. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nearby | `actor == Node` |

## Arguments

* out (string, optional) – Output encoding format. Defaults to the channel default.

## Returned objects

The operation returns one of:
* An `error_message` object if the broadcast fails.
* An `ack` object on success.

## Examples

```shellsession
$ astral-query nearby.broadcast -out json
{"Type":"ack","Object":null}
```
