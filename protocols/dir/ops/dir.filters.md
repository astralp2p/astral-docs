# dir.filters

Return the names of all registered identity filters. The op streams one `string8` per filter name and terminates with `eos`.

## Authorization

Asks [`mod.dir.apply_filters_action`](../types/mod.dir.apply_filters_action.md)`{}` before it reads any filter name. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| dir | `actor == Node` |
| dir | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Returned objects

The operation returns one of:
* A `string8` object for each registered filter name.
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query dir.filters -out json
{"Type":"string8","Object":"local"}
{"Type":"string8","Object":"friends"}
{"Type":"eos","Object":{}}
```
