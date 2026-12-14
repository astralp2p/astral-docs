# mod.user.info

A snapshot of this node's user configuration: the node's state and manager,
and on a claimed node the user, the aliases for the node and user and the
active contract under which the node operates.

## Fields

* NodeAlias (string8) – Display name of this node (resolved via `dir`). Empty
  unless `State` is `claimed`.
* UserAlias (string8) – Display name of the user (resolved via `dir`). Empty
  unless `State` is `claimed`.
* ContractID (object_id) – ID of the active contract object. Null unless
  `State` is `claimed`.
* Contract (mod.auth.signed_contract) – The active contract itself. Null
  unless `State` is `claimed`.
* State (string8) – The node's state: `fresh`, `unclaimed` or `claimed`
  ([sys, Node states](../../sys/README.md#node-states)).
* Manager (identity) – The node's
  [manager](../../sys/README.md#manager). Null when none is appointed.
* User (identity) – The swarm's user that this node belongs to: the issuer of
  the root of its Membership's chain. It differs from the issuer of `Contract`
  when a node that holds ManageSwarm issued the Membership
  ([user, Memberships](../README.md#memberships)). Null unless `State` is
  `claimed`.

`User` is the last field, so the fields before it keep their binary layout,
and a decoder that predates `User` reads them and skips it, in binary and in
JSON. A JSON `mod.user.info` written without `User` decodes with `User` null.
A binary `mod.user.info` written without `User` does not decode with this
layout: it reads as a truncated object.

## Example

```json
{
  "Type": "mod.user.info",
  "Object": {
    "NodeAlias": "phone",
    "UserAlias": "alice",
    "ContractID": "id....",
    "Contract": { "...": "..." },
    "State": "claimed",
    "Manager": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "User": "02e8a0f652652cc090714d8fb3b26cddb33458106dd8a1edf6a9d870a9007fee55"
  }
}
```
