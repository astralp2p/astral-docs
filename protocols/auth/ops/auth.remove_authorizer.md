# auth.remove_authorizer

Remove the external authorizer assigned to one action type, for every actor or for one actor. The node stops asking it at the next authorization. Removing an assignment that does not exist succeeds.

The operation removes the assignment of the key `action` and `actor`. Removing the assignment of one actor makes the assignment for the action without an actor apply to that actor again. An assignment named in `auth.yaml` returns at the next start.

## Authorization

Asks [`mod.auth.manage_authorizer_action`](../types/mod.auth.manage_authorizer_action.md)`{Action, TargetID}` before it removes the assignment. If no row passes, it returns `error_message` `not permitted`. A name in `actor` resolves first, so a caller that no row passes receives `not permitted` and never the resolve error.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| auth | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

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
