# apphost.hosts

List the nodes that host an app. A host is the issuer of an active hosting contract, one that gives the
app the [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md), whose subject is the app; this node is listed when it hosts the app. On a
`claimed` node, only hosts that are current members of its
[`Local Swarm`](../../../core-definitions/local-swarm.md) are listed: an expelled
or lapsed former member is left out. A node that is not `claimed` lists every
host.

A sibling node's app is known once its hosting contract reached this node: at a
new link to its host or to any other member that holds the contract, when a
link to one of them closes while another remains, at the
app's registration, or when the app runs swarm discovery.

## Authorization

Asks [`mod.user.see_swarm_action`](../../user/types/mod.user.see_swarm_action.md)`{}`, naming no entry, before it reads the hosting contracts. If no row passes, it returns `error_message` `not permitted`. A query that arrived over a [`Link`](../../../core-definitions/link.md) is answered `origin not allowed: network`, whatever the caller holds.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

* app (string8, required) – The app whose hosts are listed, given as a hex
  public key or a name resolved via the directory.

## Returned objects

The operation returns one of:
* An `error_message` object if the hosting contracts could not be read.
* An `identity` object for each host, each host listed once.
* An `eos` object terminating the stream.

An `app` that does not resolve, or an app with no known host, receives an `eos`
object alone.

## Examples

```shellsession
$ astral-query apphost.hosts -app chat -out json
{"Type":"identity","Object":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"}
{"Type":"identity","Object":"03a1c4e2b7f9d0581e6a3c2b4d5f6e7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f"}
{"Type":"eos","Object":null}
```
