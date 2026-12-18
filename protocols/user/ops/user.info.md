# user.info

Return the node's state and manager, and on a claimed node the user this node
belongs to: aliases of the user and node, and the active contract the node
operates under.

`State` is `fresh`, `unclaimed` or `claimed`
([sys, Node states](../../sys/README.md#node-states)). `Manager` is the
identity [`sys.register_manager`](../../sys/ops/sys.register_manager.md)
appointed, or null when none is appointed.

On a `fresh` or `unclaimed` node, the operation answers `State` and `Manager`
to every caller, and leaves `NodeAlias`, `UserAlias`, `ContractID` and
`Contract` empty. The [gate](../../apphost/README.md#gate) decides which
sessions reach the operation.

`UserAlias` names the swarm's user, which the claim stored. The issuer of
`Contract` is that user, or a manager node when it admitted this node
([Memberships](../README.md#memberships)).

## Authorization

On a `fresh` or `unclaimed` node: asks nothing. On a `claimed` node: asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{}` before it adds the aliases and the active contract to the reply. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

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
{"Type":"mod.user.info","Object":{"NodeAlias":"phone","UserAlias":"alice","ContractID":"...","Contract":{...},"State":"claimed","Manager":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"}}
```

A fresh node:

```shellsession
$ astral-query user.info -out json
{"Type":"mod.user.info","Object":{"NodeAlias":"","UserAlias":"","ContractID":null,"Contract":null,"State":"fresh","Manager":null}}
```
