# tree.get

Get the value stored at a path.

## Authorization

Asks [`mod.tree.read_action`](../types/mod.tree.read_action.md)`{Path}` before it walks the path. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| tree | `actor == Node` |
| tree | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Arguments

* path (string8, required) – The path to read.
* follow (bool) – If true, stream updates to the value as they change (the operation stays open).

## Returned objects

The operation returns one of:
* An `error_message` object if the path does not exist or there was an error.
* A `nil` object, followed by an `eos` object (or a stream of updates if `follow` is true), when the path exists but holds no value; a module setting then follows the module's built-in default.
* A typed object containing the stored value, followed by an `eos` object (or a stream of updates if `follow` is true).

## Examples

```shellsession
$ astral-query tree.get -path /mod/tcp/settings/listen -out json
{"Type":"bool","Object":false}
{"Type":"eos","Object":null}
```
