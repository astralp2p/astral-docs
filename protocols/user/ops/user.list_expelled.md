# user.list_expelled

Stream one `mod.user.signed_expulsion` per node the active contract's issuer expelled: the first that SwarmState holds for it, in the order SwarmState indexed them, terminated by `eos`. The caller must hold [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md): the user, this node and every member of the swarm pass it. Answers an `error_message` reading `no active contract` if the node has no active contract. Answers `not permitted` if the caller is not authorized.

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
