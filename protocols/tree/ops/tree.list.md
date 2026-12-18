# tree.list

List the child keys at a path.

## Authorization

Asks [`mod.tree.read_action`](../types/mod.tree.read_action.md)`{Path}` before it walks the path. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| tree | `actor == Node` |
| tree | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Arguments

* path (string8) – The path to list. Defaults to `/` if omitted.

## Returned objects

The operation returns a stream of `string8` objects, one per child key name, followed by an `eos` object.

## Examples

```shellsession
$ astral-query tree.list -path /mod -out json
{"Type":"string8","Object":"kcp"}
{"Type":"string8","Object":"log"}
{"Type":"string8","Object":"nat"}
{"Type":"string8","Object":"nearby"}
{"Type":"string8","Object":"tcp"}
{"Type":"string8","Object":"tor"}
{"Type":"string8","Object":"user"}
{"Type":"eos","Object":null}
```

```shellsession
$ astral-query tree.list -path /mod/tcp/settings -out json
{"Type":"string8","Object":"dial"}
{"Type":"string8","Object":"listen"}
{"Type":"eos","Object":null}
```
