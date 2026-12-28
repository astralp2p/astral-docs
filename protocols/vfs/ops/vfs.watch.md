# vfs.watch

Watch a VFS for changes, as Linux inotify(7) watches a filesystem. The operation answers `ack`, then the caller adds and removes watches on the same channel and receives a [`mod.vfs.watch_event`](../types/mod.vfs.watch_event.md) for each change they match.

## Authorization

Asks [`mod.vfs.read_action`](../types/mod.vfs.read_action.md)`{VFSID, Name, Path}` with the `path` argument before it looks up the VFS, and again with the path of each [`mod.vfs.add_watch`](../types/mod.vfs.add_watch.md). If no row passes and the [evaluator](../README.md#evaluator) of the VFS identity does not answer yes, it returns `error_message` `not permitted`. Each question may ask the evaluator once. An evaluator that allows some paths only refuses an opening without `path`, so its caller names a path it may read. The `path` of the opening limits no watch: each `add_watch` is allowed or refused by its own path. A watch that was added stays when the caller loses the read.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor` holds [`SwarmTrustedMemberRole`](../../user/types/mod.user.swarm_trusted_member_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == VFSID` && `actor` holds [`vfs.OwnerRole`](../../vfs/types/mod.vfs.owner_role.md), [chain root](../../auth/README.md#chain-roots) |
| vfs | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* vfs (identity) – The VFS to watch. Defaults to the caller.
* name (string8) – The name of the VFS. Defaults to `default`.
* path (string16) – The path the opening asks to read. It need not exist. Defaults to an empty path, the whole VFS.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – [`mod.vfs.add_watch`](../types/mod.vfs.add_watch.md) and [`mod.vfs.rm_watch`](../types/mod.vfs.rm_watch.md) objects. The node answers them in order.

## Watches

A watch is bound to an entry, not to a path. It follows its entry through [`vfs.move`](vfs.move.md) and stays when the content of a file is replaced. A name that is removed and created again is a new entry, which no watch is on. A watch on a folder reports the folder and its direct children, and nothing below them. A watch on a file reports the file.

A query holds at most one watch on an entry. An `add_watch` for a watched entry changes the mask of its watch and answers the same descriptor. Descriptors count from `1` and are never reused within a query. The watches end with the query, and the node stores nothing about them.

## Events

Each change raises its events once, after it commits. A refused change raises none, and a read raises none. The events of one change arrive together, and changes arrive in the order they commit. A change raises these events, in order:

| Change | Events |
|--------|--------|
| A new folder, also a missing parent | Parent: `IN_CREATE`. |
| A new file | Parent: `IN_CREATE`, `IN_MODIFY` unless the file is empty, `IN_CLOSE_WRITE`. |
| A replaced file, also with equal content | Parent and file: `IN_MODIFY`. Parent and file: `IN_CLOSE_WRITE`. |
| [`vfs.touch`](vfs.touch.md), [`vfs.chtimes`](vfs.chtimes.md) | Parent and entry: `IN_ATTRIB`. |
| [`vfs.move`](vfs.move.md) | Old parent: `IN_MOVED_FROM`. New parent: `IN_MOVED_TO`. Entry: `IN_MOVE_SELF`. |
| [`vfs.remove`](vfs.remove.md), for each removed entry, the deepest first | Entry: `IN_DELETE_SELF`, `IN_IGNORED`. Parent: `IN_DELETE`. |

An event for a parent carries the name of the entry. The order is the one Linux raises for the same change on a native folder. A VFS differs from Linux in these points: a write is one change, so it raises one `IN_MODIFY` and no `IN_OPEN`; and a removed file raises no `IN_ATTRIB`.

## Slow callers

The node never waits for a caller. A query holds a bounded number of unsent events. The events of a change that do not all fit are dropped together, and one `IN_Q_OVERFLOW` event with `WD` `-1` takes their place. Later changes are dropped without another mark until the mark is sent or a change fits. A caller that receives `IN_Q_OVERFLOW` lists the watched folders again with [`vfs.ls`](vfs.ls.md). An event equal to the unsent event before it is merged into it. An answer, and the `IN_IGNORED` event before the `ack` of an `rm_watch`, is never dropped.

A query also holds a bounded number of unsent answers. A request past that number ends the query. When the caller closes its side of the channel, the query ends and its unsent answers and events are dropped.

The node ends a query whose caller stops reading: a single write that stalls longer than the send timeout closes the channel, without an `error_message`. A caller that reads slowly keeps its query. A caller whose query ended opens a new one, adds its watches again and lists the watched folders.

The limits are keys of the module configuration. A value of `0` or below is replaced by its default.

| Key | Default | Meaning |
|-----|---------|---------|
| `watch_instance_limit` | `128` | The open `vfs.watch` queries on one VFS. |
| `watch_caller_limit` | `16` | The open `vfs.watch` queries of one caller on one VFS of another identity. |
| `watch_limit` | `8192` | The watches of one query. |
| `watch_queue_limit` | `16384` | The unsent events of one query, and separately its unsent answers. |
| `watch_send_timeout` | `10s` | The time one write to the caller may take. |

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized, `invalid name` if `name` is empty or breaks the rules of a [name](../README.md#names), `invalid path` if `path` is set and is no valid path, `no such vfs` if the identity has no VFS of that name and the call does not [create it](../README.md#creation), `no vfses left` if the call would create one above the VFS limit, or `too many instances` if the VFS, or the caller on it, has its limit of open queries.
* An `ack` object, then answers and events until the query ends.

The answer to `mod.vfs.add_watch` is one of:
* A [`mod.vfs.watch_descriptor`](../types/mod.vfs.watch_descriptor.md) object. It precedes every event of a new watch, and every change that commits after it is reported.
* An `error_message` object reading `not permitted`, `invalid path`, `invalid mask`, `not found`, `not a folder` if a parent in the path names a file or `IN_ONLYDIR` is set and the path names a file, `already exists` if `IN_MASK_CREATE` is set and the entry is watched, or `too many watches`.

The answer to `mod.vfs.rm_watch` is one of:
* An `ack` object. The `IN_IGNORED` event of the watch precedes it.
* An `error_message` object reading `invalid watch` if the query has no such watch.

The answer to any other object is an `error_message` reading `unexpected object: <type>`. An `error_message` after the `ack` answers one request and leaves the query open. An object whose type has no blueprint ends the query without an answer.

## Examples

A caller watches `/conf` for `IN_CREATE` and `IN_CLOSE_WRITE` (`264`), and `/conf/mode` is then written for the first time:

```shellsession
$ astral-query vfs.watch -in json -out json
{"Type":"ack","Object":null}
{"Type":"mod.vfs.add_watch","Object":{"Path":"/conf","Mask":264}}
{"Type":"mod.vfs.watch_descriptor","Object":{"WD":1}}
{"Type":"mod.vfs.watch_event","Object":{"WD":1,"Mask":256,"Cookie":0,"Name":"mode","ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod"}}
{"Type":"mod.vfs.watch_event","Object":{"WD":1,"Mask":8,"Cookie":0,"Name":"mode","ID":"data1csrtss41fiq9bbso9hftnd77uwo5su68na7xgueefbin7bdxpxod"}}
```
