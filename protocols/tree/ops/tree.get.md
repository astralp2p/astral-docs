# tree.get

Get the value stored at a path.

The caller must hold [`mod.tree.read_action`](../types/mod.tree.read_action.md) for the path.
The node's user, the node and a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role hold it, for every path.
The operation answers an `error_message` reading `not permitted` before any path
is walked when the caller is not authorized.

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
