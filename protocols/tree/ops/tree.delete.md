# tree.delete

Delete the value at a path.

The caller must hold [`mod.tree.write_action`](../types/mod.tree.write_action.md) for the path.
The node's user, the node and the node's [manager](../../sys/README.md#manager) hold it, for
every path. A node that holds the swarm manager role does not.
The operation answers an `error_message` reading `not permitted` before any
node is looked up when the caller is not authorized, with or without
`recursive`.

## Arguments

* path (string8, required) – The path to delete.
* recursive (bool) – Delete the node and all of its subnodes depth-first. Defaults to false.

## Returned objects

The operation returns one of:
* An `error_message` object if the path does not exist or there was an error.
* An `ack` object if the value was deleted successfully.

## Examples

```shellsession
$ astral-query tree.delete -path /tmp/mykey -out json
{"Type":"ack","Object":null}
```

```shellsession
$ astral-query tree.delete -path /tmp/mydir -recursive true -out json
{"Type":"ack","Object":null}
```
