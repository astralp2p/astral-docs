# apphost.hold_object

Place a hold on an object on behalf of the calling app, preventing it from being
purged for the hold's duration. Local-only — a query from the network is
answered `origin not allowed: network`.

The caller must hold
[`mod.apphost.hold_object_action`](../types/mod.apphost.hold_object_action.md), which names
the `id` of a single call and no object in batch mode. The node's user and the node hold it.
No app holds it: the operation holds objects for the node's own callers, and an app this node
hosts is answered `not permitted`. Whether apps may hold objects is not decided; this page
describes what the node does now.
The operation answers an `error_message` reading `not permitted` when the caller
is not authorized, before it reads any input, in single and batch mode. It places
no hold. The action names no repository and no type.

## Arguments

* id (object_id.sha256) – The object to hold. When omitted the op enters batch mode and reads object IDs from the input stream.
* duration (duration) – How long to hold the object. No duration means an indefinite hold. In batch mode the duration applies to every input.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – Object IDs to hold; consumed only when `id` is omitted, until EOS/EOF.

Every `id`, given as `id` or streamed, is a
full [`Object ID`](../../../core-definitions/object-id.md). The operation
refuses a `Partial Object ID` and stores nothing. Its `error_message` carries
the text `partial object id`, and the text `missing object id` for the zero
`Object ID`, which the operation refuses as a missing argument before it tests
for a `Partial Object ID`.

[`objects.purge`](../../objects/ops/objects.purge.md) matches a hold by the
`Object ID` it was placed under, and every `Object ID` it tests is a full
`Object ID`. A hold placed under a
[`Partial Object ID`](../../../core-definitions/object-id.md) matches no such
test, so the object it names is purged while the hold stands.

An app can hold an object before the node has its bytes, so the operation reads
no repository and resolves no `Partial Object ID`.

The `Object ID` of the `Empty Object` has a `Size` of 0 and is a full
`Object ID`, so this operation holds it like any other.

## Returned objects

With `id` set, the operation returns one of:
* An `error_message` object if the caller is missing an identity, the caller is not authorized, the object id is missing, the object id is a `Partial Object ID`, or the database call failed.
* An `ack` object if the hold was placed.

In batch mode the operation returns one `ack` or `error_message` per input, in input order; a failed input does not end the batch, and an input of an unexpected type is answered with an `error_message`. An explicit EOS input is answered with a final EOS; a stream ended by EOF is not.

## Examples

```shellsession
$ astral-query apphost.hold_object -id sha256:3b1f5d8c... -duration 24h -out text
#[ack]
```

```shellsession
$ printf '%s\n' '{"Type":"object_id.sha256","Object":"sha256:3b1f5d8c..."}' '{"Type":"object_id.sha256","Object":"sha256:9c2e41aa..."}' | astral-query apphost.hold_object -in json -out json
{"Type":"ack","Object":null}
{"Type":"ack","Object":null}
```
