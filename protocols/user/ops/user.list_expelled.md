# user.list_expelled

Stream one `mod.user.signed_expulsion` per node the active contract's issuer expelled: the first that SwarmState holds for it, in the order SwarmState indexed them, terminated by `eos`. Answers an `error_message` reading `no active contract` if the node has no active contract.

## Authorization

Asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{}` before it reads the expulsions. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

This operation takes no arguments.

## Returned objects

The operation returns one of:
* An `error_message` object if a send fails.
* One `mod.user.signed_expulsion` per node the active contract's issuer expelled: the first that SwarmState holds for it, in the order SwarmState indexed them.
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query user.list_expelled -out json
{"Type":"mod.user.signed_expulsion","Object":{...}}
{"Type":"eos","Object":""}
```
