# user.list_siblings

List the members of this node's local swarm, other than this node, that this
node holds a link with, whoever opened the link. The caller must hold
[`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md): the user, this node and every member of the swarm pass it. Answered `not permitted` otherwise.

## Arguments

* zone (zone, optional) – Accepted and ignored.

## Returned objects

The operation streams one `identity` per linked sibling, then an `eos`. An
`error_message` is returned instead if encoding fails.

## Examples

```shellsession
$ astral-query user.list_siblings -out json
{"Type":"identity","Object":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"}
{"Type":"eos","Object":""}
```
