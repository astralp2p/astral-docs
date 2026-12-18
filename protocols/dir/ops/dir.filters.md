# dir.filters

Return the names of all registered identity filters. The op streams one `string8` per filter name and terminates with `eos`.

The caller must hold [`mod.dir.apply_filters_action`](../types/mod.dir.apply_filters_action.md),
the action of [`dir.apply_filters`](dir.apply_filters.md). The node's user, the node and a holder
of the [swarm manager](../../user/types/mod.user.swarm_manager_role.md) role hold it.
The operation answers an `error_message` reading `not permitted` before any
filter name is read when the caller is not authorized.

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
