# user.info

Return the node's state and manager, and on a claimed node the user this node
belongs to: aliases of the user and node, and the active contract the node
operates under.

`State` is `fresh`, `unclaimed` or `claimed`
([sys, Node states](../../sys/README.md#node-states)). `Manager` is the
identity [`sys.register_manager`](../../sys/ops/sys.register_manager.md)
appointed, or null when none is appointed.

On a `fresh` or `unclaimed` node, the operation answers `State` and `Manager`
to every caller, and leaves `NodeAlias`, `UserAlias`, `ContractID`,
`Contract` and `User` empty. The [gate](../../apphost/README.md#gate) decides which
sessions reach the operation.

On a `claimed` node, the caller must hold `mod.user.see_swarm_action`; the user
this node belongs to and every node in the same local swarm hold it by default.
Answers `not permitted` if the caller is not authorized.

`User` is the swarm's user, the user that `UserAlias` names. The issuer of
`Contract` is not always that user: a Membership is issued by the user key, or
by a node that holds ManageSwarm and brought this node in
([Memberships](../README.md#memberships)). The node stores the user when it is
claimed: the issuer of the root of its Membership's chain. A client reads the
user from `User`, not from the issuer of `Contract`.

## Arguments

This operation takes no arguments.

## Returned objects

The operation returns one of:
* A `mod.user.info` object.
* An `error_message` object reading `not permitted` if the node is `claimed`
  and the caller is not authorized.

## Examples

```shellsession
$ astral-query user.info -out json
{"Type":"mod.user.info","Object":{"NodeAlias":"phone","UserAlias":"alice","ContractID":"...","Contract":{...},"State":"claimed","Manager":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","User":"02e8a0f652652cc090714d8fb3b26cddb33458106dd8a1edf6a9d870a9007fee55"}}
```

A fresh node:

```shellsession
$ astral-query user.info -out json
{"Type":"mod.user.info","Object":{"NodeAlias":"","UserAlias":"","ContractID":null,"Contract":null,"State":"fresh","Manager":null,"User":null}}
```
