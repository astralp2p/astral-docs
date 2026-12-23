# objects.find

Find identities that can provide a given object.

## Authorization

Asks [`mod.objects.search_object_action`](../types/mod.objects.search_object_action.md)`{ObjectID}` before it runs the finders. If no row passes, it returns `error_message` `not permitted`. Then asks [`mod.objects.register_finder_action`](../types/mod.objects.register_finder_action.md)`{}` for each registered external finder, as that finder, before it routes the call to it. If no row passes, the node removes that finder's registration and does not ask it; the operation goes on with the other finders.

**[`mod.objects.search_object_action`](../types/mod.objects.search_object_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor` holds [`SwarmTrustedMemberRole`](../../user/types/mod.user.swarm_trusted_member_role.md), [chain root](../../auth/README.md#chain-roots) |
| objects | `actor == Node` |
| vfs | `actorVFSes.HasID(ObjectID)` |

**[`mod.objects.register_finder_action`](../types/mod.objects.register_finder_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| objects | `actor == Node` |
| apphost | `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |

## Arguments

* id (object_id.sha256, required) – The id to look up.
* zone (zone) – Limits the query's routing zone and never widens it. Without it, the routing zone stands.
* out (string8) – Output format.

## Finders

Two finders are built in:

* The local finder names this node when its read-default repository holds the
  object. It takes part with the `device` or `virtual` zone.
* The swarm finder asks every other member of the swarm
  [`objects.contains`](objects.contains.md) on its `main` repository,
  concurrently, as this node, and names each member that answers true. Each
  member has 10 seconds to answer. It takes part with the `network` zone.

Registered external finders take part as well, under their own zone checks.

A query arriving from another node runs without the `network` zone, so the node
answers from its own finders and asks no further member.

The `id` can be a
[`Partial Object ID`](../../../core-definitions/object-id.md). The operation
resolves no `Partial Object ID` before the fan-out. Every `Finder` receives the
`id` as given. The local finder matches it by `Hash` inside the read-default
repository.

A `Finder` decides for itself whether it matches by `Hash` alone. A `Finder`
that matches an `Object ID` exactly contributes nothing to a call carrying a
`Partial Object ID`. A `Finder` contributing nothing does not fail the
operation, which streams the identities the other finders returned.

## Returned objects

The operation returns one of:
* An `error_message` object if `id` is missing/zero or the lookup fails.
* A stream of `identity` objects (deduplicated by string form) followed by an `eos` object. The lookup context has a one-minute timeout.

## Examples

```shellsession
$ astral-query objects.find -id data1aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -out json
{"Type":"identity","Object":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f"}
{"Type":"eos","Object":null}
```
