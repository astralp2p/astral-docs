# auth.remove_authorizer

Remove the external authorizer assigned to one action type, for every actor or for one actor. The node stops asking it at the next authorization. Removing an assignment that does not exist succeeds.

The caller must hold [`mod.auth.manage_authorizer_action`](../types/mod.auth.manage_authorizer_action.md). The node's user, the node and the node's [manager](../../sys/README.md#manager) hold it, the manager for a query that originates on this node. A query over a link and a query from an MCP agent do not pass the manager rule. A node that holds the swarm manager role does not hold it. The operation answers an `error_message` reading `not permitted` before it writes when the caller is not authorized. A name in `actor` resolves first, so a caller that is not authorized receives `not permitted` and never the resolve error.

The operation removes the assignment of the key `action` and `actor`. Removing the assignment of one actor makes the assignment for the action without an actor apply to that actor again. An assignment named in `auth.yaml` returns at the next start.

## Arguments

* action (string8, required) – Object type of the action whose authorizer is removed.
* actor (string8) – Identity, as a hex public key or a name, whose assignment is removed. Omitted or empty removes the assignment that answers for every actor.
* in (string8) – Input format.
* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized.
* An `error_message` object if `actor` does not resolve, or the removal cannot be saved.
* An `ack` object once the removal is saved.

A missing required argument is answered with an `error_message` reading `argument required: <names>`, as for every [`Op`](../../../core-definitions/op.md).

## Examples

```shellsession
$ astral-query auth.remove_authorizer -action mod.messaging.send_message_action -out json
{"Type":"ack","Object":null}
```

```shellsession
$ astral-query auth.remove_authorizer -action mod.messaging.send_message_action -actor alice -out json
{"Type":"ack","Object":null}
```
