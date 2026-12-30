# vfs

The `vfs` protocol gives an identity trees of named folders and files. Each tree is a VFS. A VFS belongs to the identity that names it, and one identity holds zero or more VFSes, told apart by their names ([Names](#names)). An operation that is given no `name` acts on the VFS named `default`. A file holds one object in the `local` repository group, and its [`mod.vfs.entry`](types/mod.vfs.entry.md) reports the [`Object ID`](../../core-definitions/object-id.md) of that content. A folder's entry reports the `Object ID` of its [`mod.vfs.directory`](types/mod.vfs.directory.md), the canonical form of the folder, and the `Object ID` of the root directory identifies the whole VFS. The node also stores each directory as an object in the `local` repository group (see [Directories](#directories)). A VFS holds the `Object ID` of each of its files and the current directory of each of its folders, so [`objects.purge`](../objects/ops/objects.purge.md) never deletes them. Every change to a VFS is complete or absent, and changes to one VFS happen one at a time.

A path starts with `/`, joins names with `/`, and has no empty segment and no trailing `/` except the root `/`. A path in a request is at most 4096 bytes. A name is valid UTF-8 of 1 to 255 bytes, contains no `/` and no NUL byte, and is not `.` and not `..`. Names compare byte by byte, with no Unicode normalization and no case rule. A path that breaks these rules is refused with `invalid path` and is never repaired. Each entry, file or folder, uses one inode. The root uses no inode. The limits of an identity bound all its VFSes together, and no VFS has limits of its own ([Limits](#limits)). No operation deletes a VFS.

The read operations [`vfs.ls`](ops/vfs.ls.md), [`vfs.stat`](ops/vfs.stat.md), [`vfs.statfs`](ops/vfs.statfs.md), [`vfs.read`](ops/vfs.read.md) and [`vfs.watch`](ops/vfs.watch.md) answer to [`mod.vfs.read_action`](types/mod.vfs.read_action.md). The write operations [`vfs.write`](ops/vfs.write.md), [`vfs.mkdir`](ops/vfs.mkdir.md), [`vfs.move`](ops/vfs.move.md), [`vfs.remove`](ops/vfs.remove.md), [`vfs.touch`](ops/vfs.touch.md) and [`vfs.chtimes`](ops/vfs.chtimes.md) answer to [`mod.vfs.write_action`](types/mod.vfs.write_action.md). The manage operations [`vfs.volumes`](ops/vfs.volumes.md), [`vfs.create`](ops/vfs.create.md) and [`vfs.set_quota`](ops/vfs.set_quota.md) answer to [`mod.vfs.manage_action`](types/mod.vfs.manage_action.md). [`vfs.set_evaluator`](ops/vfs.set_evaluator.md) answers to the identity it sets, the node's user, the node, the node's [manager](../sys/README.md#manager) and a holder of `mod.vfs.manage_action`. Every operation except `vfs.volumes` and [`vfs.authorize`](ops/vfs.authorize.md) takes `vfs`, the VFS identity, and every one of them except `vfs.set_quota` and `vfs.set_evaluator` also takes `name`, the name of the VFS. `vfs.set_quota` and `vfs.set_evaluator` act on the identity, not on one VFS. `vfs` defaults to the caller, except in `vfs.create`, `vfs.set_quota` and `vfs.set_evaluator`, where it is required. `name` is optional in every operation that takes it and defaults to `default`. A caller may read and change each of its own VFSes, as a holder of the [VFS owner](types/mod.vfs.owner_role.md) role, and the node's user and the node may read and change any VFS. The owner role belongs to the identity, not to one VFS: it covers every VFS of the identity, whatever its name. The node's [manager](../sys/README.md#manager) may read any VFS and run the manage operations. As itself it changes no VFS but its own; when it routes a query as the node, the node's write applies. A [swarm trusted member](../user/types/mod.user.swarm_trusted_member_role.md), and so a swarm manager, may read any VFS and change none. The read of a trusted member, and of the user through that role, and the read and write of a VFS owner for its own VFSes, may be passed down a contract, because both roles are [chain roots](../auth/README.md#chain-roots). The node holds the owner role for its own VFSes, and the trusted member role once it holds the swarm manager role. The rows of the manager, the user and the node for these actions answer the direct caller alone and pass nothing down by themselves: a contract of the user grants a read through the trusted member role only, and a contract of the manager grants one only when the manager holds a chain root. No contract passes a write of another identity's VFS. A caller that names itself as `vfs`, with a name it does not have, creates that VFS when it holds the hosted identity role ([Creation](#creation)). Any other caller that names itself is answered `not permitted` when it has no VFS on the node, because it holds no owner role, and `no such vfs` when it has one under another name. `invalid name` and `no such vfs` reach only a caller that is allowed, such as the VFS owner, the user, the node, the manager, or a trusted member reading. Any other caller is allowed when it holds a signed contract whose clause for `mod.vfs.read_action` or `mod.vfs.write_action` covers the VFS in its `Constraints` and whose issuer roots the clause, or else when the [evaluator](#evaluator) of the VFS identity answers yes. A clause covers every VFS of an identity it lists, and one VFS of a [`mod.vfs.ref`](types/mod.vfs.ref.md) it lists. Write permission does not imply read permission. An operation checks authorization first, then looks up the VFS, where it answers `invalid name`, creates the VFS, or answers `no such vfs`, then checks the path. The node is its own evaluator, and it answers only for its VFS `swarmstate` ([The node's own VFS](#the-nodes-own-vfs)). The `vfs` operations are not on the token-less list of the [apphost gate](../apphost/README.md#gate).

## Names

The name of a VFS follows the rules of an entry name: valid UTF-8 of 1 to 255 bytes, with no `/` and no NUL byte, and not `.` and not `..`. Names compare byte by byte. An operation that is given no `name` uses `default`, the name of a VFS that every node creates for itself. An empty `name`, or a name that breaks these rules, is refused with `invalid name`. The pair of `vfs` and `name` names one VFS, and an operation acts on that VFS alone. Two VFSes of one identity are separate: each has its own entries, root `Object ID`, usage and inodes. They share the limits of their identity ([Limits](#limits)) and its [evaluator](#evaluator), which sees the name of the VFS in each question. An action that names one VFS carries `default` when the call gives no `name`, and otherwise the name as sent. Authorization runs before the name is checked, so an action for a name that breaks the rules carries that name as sent, and the lookup then answers `invalid name`. An empty `Name` never stands for `default`.

[`vfs.volumes`](ops/vfs.volumes.md) lists every VFS of the node, and [`mod.vfs.info`](types/mod.vfs.info.md) reports the identity and the name of each.

## Creation

An identity creates its own VFSes by using them. When a read or a write operation names a VFS that does not exist, the VFS identity is the caller, and the caller holds [`mod.apphost.hosted_identity_role`](../apphost/types/mod.apphost.hosted_identity_role.md), the operation creates the VFS with an empty root folder and then acts on it. An app this node hosts holds that role, and so do the node, the user, a swarm member, and an app that a swarm member hosts, which calls over a link. The name may be `default` or any other valid name, and a query from the network creates a VFS like a local one.

* A read creates too: [`vfs.ls`](ops/vfs.ls.md) of `/` on a new VFS answers an empty folder, and [`vfs.stat`](ops/vfs.stat.md) of a file answers `not found`. A mistyped `name` therefore creates an empty VFS, which counts toward the VFS limit, and no operation deletes it.
* The VFS is created before the operation checks the path and does its work, so it stays when the operation then fails.
* A call refused with `not permitted` or `invalid name` creates nothing. A call on the VFS of another identity never creates it, whoever calls: a caller that is allowed is answered `no such vfs`.
* Calls that create the same VFS at the same time create one.

[`vfs.create`](ops/vfs.create.md) creates a VFS without using it: a caller that holds the role creates its own, and a holder of [`mod.vfs.manage_action`](types/mod.vfs.manage_action.md) creates one of any identity. The node creates its own `default` VFS at start, and its user module creates its VFS `swarmstate`. A registration creates none.

## Limits

An identity has three limits, and each bounds all its VFSes together. No VFS has limits of its own, so the VFSes of one identity draw on the same room:

* The byte limit bounds the usage of the identity: the sum of the bytes of file content over its VFSes. Each VFS counts each distinct file `Object ID` once, so content that two VFSes of the identity hold counts in each.
* The inode limit bounds the inodes of the identity: the sum of the inodes in use over its VFSes.
* The VFS limit bounds the number of VFSes of the identity, `default` included.

[`vfs.set_quota`](ops/vfs.set_quota.md) sets the limits of one identity, and the identity needs no VFS for it. A limit that `vfs.set_quota` never set takes its value from a key of the module configuration, read when the limit is checked. Each limit falls back on its own, so an identity whose byte limit was set still follows the configuration for its inode limit and its VFS limit. `0` means no limit, in the configuration and in `vfs.set_quota` alike.

| Key | Default | Meaning |
|-----|---------|---------|
| `byte_limit` | `1073741824` | The byte limit of an identity, in bytes (1 GiB). |
| `inode_limit` | `1000000` | The inode limit of an identity. |
| `vfs_limit` | `16` | The VFS limit of an identity: the number of its VFSes, `default` included. |

A change that would grow the usage of the identity above its byte limit answers `quota exceeded`, and a change that would grow its inodes above its inode limit answers `no inodes left`. Such a change changes nothing. The node checks the limits in the same transaction as the change. A change that grows neither passes, even when the identity is above a limit, so a remove always fits. [`vfs.write`](ops/vfs.write.md) cuts its stream off early: when the received bytes exceed the bytes left under the byte limit of the identity, plus the size of the file being replaced.

Creating a VFS when the identity already holds as many VFSes as its VFS limit answers `no vfses left` and creates nothing. The node counts the VFSes of the identity and creates the new one in one transaction. Every way of [creating a VFS](#creation) checks the limit. The limit never refuses a VFS that exists: a request to create one answers as it would without the limit, and counts nothing.

A limit below the current usage, inodes or number of VFSes is accepted. It refuses further growth and new VFSes, and it removes nothing.

Limits are local state of the node. No contract carries them, and only `vfs.set_quota` changes them; it refuses a query from the network. [`mod.vfs.info`](types/mod.vfs.info.md) reports the usage and the limits of the identity beside the usage of the one VFS, so [`vfs.statfs`](ops/vfs.statfs.md) shows the caller the room the identity has left.

A VFS under a new name draws on the same limits as the other VFSes of its identity, so it gives the identity no more room.

## Directories

The node database is the working store of a VFS. The node keeps the `Object ID` of each folder's directory with the entry, and a change in a folder clears the `Object ID` of that folder and of every folder above it, up to the root. A cleared `Object ID` is computed again from the entries, and the directory is then stored in the `local` repository group. A directory is stored before its folder keeps the new `Object ID`. Directory bytes do not count in the usage of a VFS or of its identity; the inode limit of the identity bounds them.

A VFS with a cleared root `Object ID` is pending. The node computes a pending VFS in the background, with one worker for the node, the most overdue VFS first:

* A VFS is due when it has not changed for the quiet time, or at the latest when it has been pending for the longest wait, even while it keeps changing.
* A background compute is charged one token per byte of each directory it stores, and at least the minimum charge per directory. Each VFS has a token bucket that refills at the refill rate up to the bucket size. A due VFS whose bucket cannot pay waits until it can. A compute larger than the bucket waits for a full bucket.
* Background computes of all VFSes together stay within the node rate: a compute starts no earlier than the end of the one before plus its charge at the node rate.
* A failed store keeps the VFS pending, and the node tries again after the longest wait.
* The pending state and the buckets live in memory. At start every VFS with a cleared root `Object ID` is pending, and every bucket is full.

A request that needs a cleared `Object ID`, through [`vfs.ls`](ops/vfs.ls.md), [`vfs.stat`](ops/vfs.stat.md), [`vfs.statfs`](ops/vfs.statfs.md), [`vfs.volumes`](ops/vfs.volumes.md), [`vfs.move`](ops/vfs.move.md), [`vfs.touch`](ops/vfs.touch.md) or [`vfs.chtimes`](ops/vfs.chtimes.md), computes and stores it at once. Such a request is not charged and never waits for tokens. It waits for a compute of the same VFS that runs, and answers its result. When the store fails, the request still answers the `Object ID`, and a later compute stores the directory. A request for an `Object ID` that is kept stores nothing.

A directory that a folder no longer has is replaced. The node notes a replaced directory when the change commits, and a sweeper deletes it once the grace time has passed since the note, unless a holder holds it: a folder whose directory it is again, a folder of another VFS, or any other holder of the objects module. The objects module checks the holders again under the lock of each repository, as `objects.purge` does, and keeps a directory that a repository committed after the note. A directory kept by that check is noted again, so its grace time starts over. A note made again after the sweeper read it keeps its own grace time. The sweeper runs every sweep interval, so a replaced directory that nothing holds is deleted within the grace time plus one sweep interval. A directory already gone counts as deleted. A directory the sweeper could not delete, and a directory stored but taken by no folder after a failure, stays until `objects.purge` deletes it. The node never deletes and stores the same directory at once.

The keys of the module configuration:

| Key | Default | Meaning |
|-----|---------|---------|
| `directory_quiet_time` | `5s` | The time without a change after which a pending VFS is due. |
| `directory_longest_wait` | `60s` | The longest time a VFS is pending before it is due; also the wait before a retry. |
| `directory_bucket_size` | `8388608` | The token bucket of one VFS, in bytes. |
| `directory_refill_rate` | `4096` | The refill of one bucket, in bytes per second. |
| `directory_min_charge` | `4096` | The least charge for one stored directory, in bytes. |
| `directory_node_rate` | `32768` | The bound on background computes of all VFSes together, in bytes per second. |
| `directory_sweep_interval` | `10m` | The time between two runs of the sweeper. |
| `directory_grace_time` | `1h` | The time a replaced directory stays before the sweeper deletes it. |

A value of `0` or below is replaced by its default. A `directory_min_charge` above `directory_bucket_size` sets both to their defaults.

## Evaluator

Each identity may name one evaluator, and that evaluator answers for every VFS of the identity, whatever its name. A named VFS is a partition of its identity and has no evaluator of its own. An evaluator is an endpoint of the form `astral://<identity-or-alias>:<op>` that decides, at the moment of access, who else may read or write the VFSes of the identity. The field is empty by default, and an empty field asks no one. [`vfs.set_evaluator`](ops/vfs.set_evaluator.md) sets and clears it for an identity, which needs no VFS for it, and [`mod.vfs.info`](types/mod.vfs.info.md) reports it for each VFS of the identity. A registration sets none, so an app that decides about its own VFSes names itself, with the endpoint `astral://<app identity>:vfs.authorize`. [Creating a VFS](#creation) leaves the evaluator of the identity as it is, so the new VFS is answered by the evaluator its identity already names, or by none. At every start the node names itself the evaluator of its own identity, with the endpoint `astral://<node identity>:vfs.authorize`. Any identity may be the evaluator, and `vfs.authorize` is the default op. The identity may name `vfs.authorize` of any identity, or any op of itself; the node's user, the node and a holder of `mod.vfs.manage_action` may name any op of any identity. The rule keeps an app from making the node run another identity's op with the node's authority. An endpoint with query arguments or a caller part is refused when it is set, and a stored endpoint of another form refuses without a question.

The evaluator is a property of the identity, not of one VFS. The node asks it about [`mod.vfs.read_action`](types/mod.vfs.read_action.md) and [`mod.vfs.write_action`](types/mod.vfs.write_action.md) only, and only about the VFSes of its identity. It never asks about [`mod.vfs.manage_action`](types/mod.vfs.manage_action.md). The VFS identity, the node's user and the node are allowed without a question. Every read and write operation first asks the node's own rules: the authorizers of its modules (the VFS owner, the node's user, the node, the read rule of the node's [manager](../sys/README.md#manager) and of a [swarm trusted member](../user/types/mod.user.swarm_trusted_member_role.md)), and stored contracts. Only when they refuse does the operation ask the evaluator, once, about its own caller. A yes allows the action. A no, or a question that fails, refuses it. The evaluator is never asked while a contract chain is walked: a contract whose subject is the caller never makes the node ask the evaluator about the contract's issuer, so a right that only the evaluator grants is not passed on by contract. Every question is put again; the node remembers no answer.

The node puts the question as a query from the node identity to the evaluator's identity, on the endpoint's op, with no arguments. It sends the action as the channel's single input object, a `mod.vfs.read_action` or a `mod.vfs.write_action` whose `ActorID` is the identity asking for access, whose `VFSID` and `Name` are the identity and the name of the VFS, and whose `Path` is the path the operation names. `Name` is `default` when the operation was given no `name`. Because the question carries `Name`, one evaluator may answer one VFS of the identity differently from another. It reads one object back:

* An [`ack`](../../primitive-types/ack.md) allows the action.
* Any other object, such as an [`error_message`](../../primitive-types/error_message.md), refuses it.
* An evaluator that cannot be resolved or reached, rejects the query, closes the channel, or does not read the question or answers nothing within the timeout refuses it. The timeout bounds the whole question, sending the action and reading the answer. The timeout is the auth module's default for an external question, 250 milliseconds.
* An actor that is the evaluator's own identity is refused without a question, because an authority cannot decide its own access.

The node bounds by the timeout the routing of the question to the evaluator as well: an evaluator endpoint that takes the query and neither accepts nor rejects it refuses the question when the timeout ends. A read by `Object ID` through [`mod.objects.read_object_action`](../objects/types/mod.objects.read_object_action.md) is allowed without a question when the actor is the identity of any VFS that holds the object ([`mod.objects.search_object_action`](../objects/types/mod.objects.search_object_action.md) likewise). The node asks no evaluator for it.

This is the form in which the `auth` module asks an external authority over `astral://`. An app that evaluates its VFSes registers a handler for `vfs.authorize` with [`apphost.register_handler`](../apphost/ops/apphost.register_handler.md), reads the action, and answers `ack` or `error_message`. An app that names itself and does not serve `vfs.authorize` refuses every question, so every actor the built-in rules refuse waits up to the timeout before it is refused.

The same exchange put by hand to an app that evaluates its VFSes, which answers yes:

```shellsession
$ astral-query 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f:vfs.authorize -in json -out json
{"Type":"mod.vfs.read_action","Object":{"Nonce":"a1b2c3d4e5f60718","ActorID":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","VFSID":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f","Name":"default","Path":"/notes/today.txt"}}
{"Type":"ack","Object":null}
```

### The node's own VFS

The node has a VFS `default` and, with the user module, a VFS `swarmstate`, which is for SwarmState alone. The node serves [`vfs.authorize`](ops/vfs.authorize.md) for its VFSes and answers only the node; a query from any other caller is rejected. It allows a `mod.vfs.read_action` whose `VFSID` is the node and whose `Name` is `swarmstate` by the rules of the user module ([user, SwarmState files](../user/README.md#swarmstate-files)). It refuses every `mod.vfs.write_action`, every other name, every other path, and every question on a node without the user module. The node is the evaluator of its identity, so it is also asked about its VFSes of other names, `default` among them, and it refuses every such question. The VFSes of any other identity are answered by the evaluator of that identity.
