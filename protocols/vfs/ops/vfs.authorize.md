# vfs.authorize

Decide whether the actor of one action may read or write a VFS. This is the default op of an [evaluator](../README.md#evaluator): an app serves it for its own VFS, and the node serves it for the node's own VFS ([The node's own VFS](../README.md#the-nodes-own-vfs)). The node puts the question to the evaluator of a VFS when its own rules refuse the caller of a read or write operation.

The operation asks no action: it serves the node alone, and a query from any other caller is rejected. It reads one [`mod.vfs.read_action`](../types/mod.vfs.read_action.md) whose `VFSID` is the node and answers `ack` when the user module allows its actor to read its `Path` ([user, SwarmState files](../../user/README.md#swarmstate-files)). It answers an `error_message` reading `not permitted` for any other action, any other VFS and any other path.

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – One `mod.vfs.read_action` or `mod.vfs.write_action`.

## Returned objects

The operation returns one of:
* An `ack` object if the action is allowed.
* An `error_message` reading `not permitted` if it is not.

## Examples

The question the node puts to itself about a member that reads an entry file:

```shellsession
$ astral-query 03c8...:vfs.authorize -in json -out json
{"Type":"mod.vfs.read_action","Object":{"Nonce":"a1b2c3d4e5f60718","ActorID":"02ab...","VFSID":"03c8...","Path":"/swarmstate/mod.auth.signed_contract/data1..."}}
{"Type":"ack","Object":null}
```
