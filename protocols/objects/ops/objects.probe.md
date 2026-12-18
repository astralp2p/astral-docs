# objects.probe

Probe an object to determine its astral type, MIME type, host repository, read latency, and `Object ID`.

The caller must hold [`mod.objects.read_object_action`](../types/mod.objects.read_object_action.md) for the object named by `id` and the repository named by `repo`; when the ids are streamed, the action names no object. The node's user, the node and a holder of the [swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) role, which a [swarm manager](../../user/types/mod.user.swarm_manager_role.md) also holds, pass it. A VFS identity passes it for an object its VFS holds. Any other identity passes it only through a signed contract that carries the action. The operation answers an `error_message` reading `not permitted` before any repository is opened when the caller is not authorized.

## Arguments

* id (object_id.sha256) – Id to probe. If omitted, the operation streams ids from the input.
* repo (string8) – Repository to probe in. Defaults to the read-default repository.
* in (string8) – Input format.
* out (string8) – Output format.
* (stream) – When `id` is omitted, a stream of `object_id.sha256` objects to probe. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not.

Each id, given as `id` or streamed, can be a
[`Partial Object ID`](../../../core-definitions/object-id.md). The lookup
matches it by `Hash` inside the selected repository. A full `Object ID`
matches only an object with that `Size` and that `Hash`.

A probe is a housekeeping read, whoever asks. It never counts as a touch of the object ([Read counting](objects.read.md#read-counting)).

## Returned objects

The operation returns one of:
* An `error_message` object if the repository is not found, the probe fails, or an unexpected object is received on the input stream. A lookup of a `Partial Object ID` fails when a repository that stores objects itself does not support lookup by `Hash`; that `error_message` carries the text `hash lookup: unsupported operation`. A repository that cannot look up by `Hash` reports it for a `Partial Object ID` alone, never for a full `Object ID`.
* An `eos` object answering an explicit `eos` input.
* A `mod.objects.probe` object for each id (one shot if `id` was given, otherwise one per streamed id).

## Examples

```shellsession
$ astral-query objects.probe -id data1aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -out json
{"Type":"mod.objects.probe","Object":{"Mime":"text/plain; charset=utf-8","ObjectID":"data1aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","Repo":"local","Time":421000,"Type":"string8"}}
```

Probing the untyped payload `hello` by its `Partial Object ID`:

```shellsession
$ astral-query objects.probe -id data0ym81js7f9cfdbauqoq3kash6f8o5naxfa878ejx8gbbuckjazgbr -out json
{"Type":"mod.objects.probe","Object":{"Mime":"text/plain; charset=utf-8","ObjectID":"data1km81js7f9cfdbauqoq3kash6f8o5naxfa878ejx8gbbuckjazgbr","Repo":"local","Time":421000,"Type":""}}
```
