# objects.create

Create a new object by streaming raw payload chunks into a repository.

The caller must hold [`mod.objects.store_object_action`](../types/mod.objects.store_object_action.md) for the repository named by `repo`. The node's user and the node pass it. No role backs it and no chain root answers it, so an app the node hosts is refused: it keeps its files in its own [VFS](../../vfs/README.md) and uses no raw object API. The operation answers an `error_message` reading `not permitted` before any repository is opened when the caller is not authorized.

## Arguments

* alloc (uint64) – Pre-allocation hint in bytes for the underlying writer.
* repo (string8) – Repository name. Defaults to the write-default repository.
* in (string8) – Input format for streamed payload objects.
* out (string8) – Output format.
* (stream) – A stream of `blob` chunks terminated by a `mod.objects.commit_msg` object. Closing before commit discards the data.

## Returned objects

The operation returns one of:
* An `error_message` object if the repository is not found or write/commit fails.
* An `ack` object acknowledging the open writer, then either an `object_id.sha256` (on successful commit) or an `error_message` (on commit failure).

The `ack` is a readiness `ack`, and `mod.objects.commit_msg` is a typed input terminator — see [Op modes & composition § Control signals](../../../topics/op-modes.md#control-signals).

## Examples

```shellsession
$ astral-query objects.create -repo local -out json
{"Type":"ack","Object":null}
{"Type":"object_id.sha256","Object":"data1aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}
```
