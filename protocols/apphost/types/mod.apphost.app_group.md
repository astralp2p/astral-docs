# mod.apphost.app_group

The unsigned body of an app group: a named group of apps in a swarm. A hosted app creates it with
[`apphost.create_group`](../ops/apphost.create_group.md), and its host signs it. Wrap the body in
[`mod.apphost.signed_app_group`](mod.apphost.signed_app_group.md) before storing or propagating it.
The ID of a group is the entry ID of that signed form.

`Name` is for people and tells one group from another. `Purpose` is what apps look for, and groups may
share one: a swarm may hold a home wiki and a work wiki, both with the purpose `wiki`. Every member
keeps the group for good, so neither field holds a secret.

## Admission

SwarmState admits a group when all of these hold:

* `Host` is a member of the swarm, and the signature verifies against it.
* The body is well formed: a non-nil `Host` and `CreatedBy`, and a `Name` and a `Purpose` that keep the
  rules below.
* The set holds the hosting contract of the creator: a
  [`mod.apphost.hosted_identity_role`](mod.apphost.hosted_identity_role.md) contract from `Host` to
  `CreatedBy`.

Until the set holds that contract, the group is `NotYet`
([user, Admission](../../user/README.md#admission)). Admission does not compare names, since two nodes may
create one name before they sync, and every node keeps the same set
([apphost, App groups](../README.md#app-groups)).

## Fields

* Host (identity) – The node that hosts the creator, and the signer.
* CreatedBy (identity) – The app that creates the group, its first member.
* CreatedAt (time) – Time the group was created, as the host states it. Nothing proves it.
* Name (string8) – 1 to 64 bytes of printable UTF-8, with no space at either end.
* Purpose (string8) – 1 to 32 bytes of `a`-`z`, `0`-`9`, `.`, `_` and `-`.

The signable text is one ASCII line. It leaves the name out, which may hold any printable UTF-8:

```
<host> creates an app group for <created by> with purpose <purpose>
```

## Example

```json
{
  "Type": "mod.apphost.app_group",
  "Object": {
    "Host": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "CreatedBy": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
    "CreatedAt": "2026-12-31T10:00:00Z",
    "Name": "Home wiki",
    "Purpose": "wiki"
  }
}
```
