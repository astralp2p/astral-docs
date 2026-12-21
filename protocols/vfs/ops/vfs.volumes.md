# vfs.volumes

List the facts of every VFS of the node.

## Authorization

Asks [`mod.vfs.manage_action`](../types/mod.vfs.manage_action.md)`{}` before it lists the VFSes. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) gets `error_message` `not permitted` before the check, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

This operation takes no arguments.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the query comes from the network or the caller is not authorized. An `error_message` for a failed lookup ends the stream and follows any `mod.vfs.info` already sent.
* A [`mod.vfs.info`](../types/mod.vfs.info.md) object for each VFS, in the order the VFSes were created. Each VFS of an identity has its own `mod.vfs.info`, told apart by its `Name`.
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query vfs.volumes -out json
{"Type":"mod.vfs.info","Object":{"Evaluator":"astral://0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c:vfs.authorize","IdentityInodeLimit":0,"IdentityInodes":1,"IdentityQuota":0,"IdentityUsage":6,"InodeLimit":1000000,"Inodes":1,"Name":"default","Quota":1073741824,"Root":"data1fysiashf4okmwa1g9o54m3h41m1i6xgjt39as4ws39q5hfyxuo8iq","Usage":6,"VFS":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"}}
{"Type":"eos","Object":null}
```
