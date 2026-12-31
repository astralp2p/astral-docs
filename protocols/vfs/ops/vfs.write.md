# vfs.write

Create or replace a file of a VFS. The operation answers `ack` when its writer is open, receives the content as `blob` chunks until a `mod.objects.commit_msg`, commits the content to the default write repository, and answers the entry.

## Authorization

Asks [`mod.vfs.write_action`](../types/mod.vfs.write_action.md)`{VFSID, Name, Path}` before it looks up the VFS and opens the writer. If no row passes and the [evaluator](../README.md#evaluator) of the VFS identity does not answer yes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser`, [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |

## Arguments

* vfs (identity) – The VFS to change. Defaults to the caller.
* name (string8) – The name of the VFS. Defaults to `default`.
* path (string, required) – The file to create or replace.
* (stream) – `blob` objects holding the content, in order, then one [`mod.objects.commit_msg`](../../objects/types/mod.objects.commit_msg.md). A `blob` is an untyped object, so the `json` format cannot carry it. Send the stream in the `text` format, where a `blob` is `#[]:` followed by its Base64 payload.

The operation checks the VFS and the path before it opens the writer, so `is a folder` and `not a folder` arrive before the `ack`. The missing parent folders of `path` are created. A file at `path` is replaced, and a folder at `path` is refused. Content of no bytes, such as a commit message that follows no `blob`, stores an empty file. The entry `ID` of an empty file is the `Object ID` of the empty content, `Size` 0 with the SHA-256 hash of no bytes. The content goes to the group `local`, and the node never purges it while a file of any VFS holds its `Object ID`.

The stream is cut off when the received bytes exceed the bytes left under the byte limit of the identity, over all its VFSes, plus the size of the file being replaced ([Limits](../README.md#limits)). The operation then answers `quota exceeded`, discards the writer and commits nothing. After the commit the operation checks the byte limit and the inode limit of the identity against its usage and its inodes as they are, and a change that would grow either above its limit changes nothing ([Limits](../README.md#limits)). A stream that ends before the commit message changes nothing and receives no further answer. The content of a refused write stays in the repository, unheld, until a purge deletes it.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, `invalid path` if `path` breaks the rules of a path, `is a folder` if a folder is at `path`, `not a folder` if a parent in `path` names a file, `no storage` if the node has no writable repository, `quota exceeded` if the change would grow the usage of the identity above its byte limit, `no inodes left` if the change would grow the inodes of the identity above its inode limit, `unexpected object: <type>` if the stream carries a decoded object other than `blob` or `mod.objects.commit_msg`, `stream corrupted: blueprint not found: <type>` if the stream carries an object whose type has no blueprint, or another error of the stream or of the writer if it fails. An `error_message` after the `ack` ends the operation, and the VFS is unchanged.
* An `ack` object acknowledging the open writer, then a [`mod.vfs.entry`](../types/mod.vfs.entry.md) object for the file after the commit. The entry has the node's time as `ModTime`. A new file has the node's time as `CreationTime`, and a replaced file keeps its `CreationTime`.

## Examples

```shellsession
$ printf '%s\n%s\n' '#[]:aGVsbG8K' '#[mod.objects.commit_msg]' | astral-query vfs.write -path /notes/a.txt -in text -out json
{"Type":"ack","Object":null}
{"Type":"mod.vfs.entry","Object":{"Flags":0,"ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod","ModTime":"2026-11-13T09:12:44.123456789Z","CreationTime":"2026-11-13T09:12:44.123456789Z","Name":"a.txt"}}
```
