# objects.contains

Check whether a repository might contain an object method nature is probabilistic.

The caller must hold [`mod.objects.search_object_action`](../types/mod.objects.search_object_action.md) for the object named by `id` and the repository named by `repo`; when the ids are streamed, the action names no object. The node's user, the node and a holder of the [swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) role, which a [swarm manager](../../user/types/mod.user.swarm_manager_role.md) also holds, pass it. A VFS identity passes it for an object its VFS holds. Any other identity passes it only through a signed contract that carries the action. The operation answers an `error_message` reading `not permitted` before any repository is opened when the caller is not authorized.

## Arguments

* repo (string8, required) – Name of the repository to check.
* id (object_id.sha256) – The id to check for. If omitted, the operation streams ids from the input.
* in (string8) – Input format for streamed ids.
* out (string8) – Output format.
* (stream) – When `id` is omitted, a stream of `object_id.sha256` objects to check. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not.

Each id, given as `id` or streamed, can be a
[`Partial Object ID`](../../../core-definitions/object-id.md). The lookup
matches it by `Hash` inside the selected repository. A full `Object ID`
matches only an object with that `Size` and that `Hash`.

## Returned objects

The operation returns one of:
* An `error_message` object if the repository is not found, the lookup fails, or an unexpected object is received on the input stream. A lookup of a `Partial Object ID` fails when a repository that stores objects itself does not support lookup by `Hash`; that `error_message` carries the text `hash lookup: unsupported operation`. A repository that cannot look up by `Hash` reports it for a `Partial Object ID` alone, never for a full `Object ID`.
* An `eos` object answering an explicit `eos` input.
* A `bool` object for each id (one shot if `id` was given, otherwise one per streamed id).

## Examples

```shellsession
$ astral-query objects.contains -repo local -id data1aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -out json
{"Type":"bool","Object":true}
```
