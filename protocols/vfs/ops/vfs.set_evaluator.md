# vfs.set_evaluator

Set or clear the evaluator of an identity: the endpoint the node asks about a read or a write of any VFS of the identity that the built-in rules refuse. See [Evaluator](../README.md#evaluator).

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{VFSID}`, with an empty `Name`, before it sets the evaluator; a caller that passes may name any op of any identity. If no row passes, only the identity that `vfs` names goes on, and it may name only `vfs.authorize` of any identity, or any op of itself; any other caller gets `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller is or holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity, required) – The identity whose evaluator is set. It needs no VFS.
* endpoint (string8) – The evaluator, `astral://<identity-or-alias>:<op>`, at most 255 bytes. Defaults to empty, which clears the evaluator.

The operation takes no `name`: the evaluator belongs to the identity and answers for every VFS of the identity, whatever its name, and no VFS has an evaluator of its own. The question the node puts to it carries the `Name` of the VFS asked about. The identity needs no VFS: the operation succeeds for an identity that has none, and an evaluator set before its first VFS answers for that VFS. The endpoint carries no query arguments (`?`), no caller part (`<caller>@`), a non-empty identity or alias and a non-empty op, each of the characters `a-z`, `A-Z`, `0-9`, `_`, `.` and `-`. An endpoint of any other form, `http://` and `https://` included, is refused with `invalid endpoint` and leaves the evaluator unchanged. The default op is `vfs.authorize`. The identity may name `vfs.authorize` of any identity, or any op of itself, written as its identity; the node's user, the node and a holder of `mod.vfs.manage_action` may name any op of any identity. Any other op answers the identity `not permitted`, because the node asks the evaluator as itself. The node checks the form again each time it asks, and refuses without a question when the stored endpoint is of another form. The node does not ask the evaluator when the field is set, so an evaluator that is not running is accepted. An alias in the endpoint is resolved each time the evaluator is asked. Creating a VFS with [`vfs.create`](vfs.create.md) leaves the evaluator of the identity as it is. [`apphost.register`](../../apphost/ops/apphost.register.md) with `Evaluator` false leaves the evaluator of the new app empty.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network or the caller is not authorized.
* An `error_message` object reading `invalid endpoint` if `endpoint` is not empty and is not `astral://<identity-or-alias>:<op>` of at most 255 bytes.
* An `error_message` object reading `not permitted` if the caller is the identity itself and `endpoint` names an op other than `vfs.authorize` of another identity.
* An `ack` object if the evaluator was set or cleared.

## Examples

```shellsession
$ astral-query vfs.set_evaluator -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -endpoint astral://02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f:vfs.authorize -out json
{"Type":"ack","Object":null}
```

Clearing the evaluator:

```shellsession
$ astral-query vfs.set_evaluator -vfs 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -out json
{"Type":"ack","Object":null}
```
