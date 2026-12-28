# auth.set_authorizer

Assign an external authorizer to one action type, for every actor or for one actor. The node asks the authorizer last, after its modules and the contract chain, whenever it authorizes that action type ([auth, Authority](../README.md#authority)). The assignment is saved and applies to the next authorization.

An assignment is keyed by `action` and `actor`. Setting a key that already has an assignment replaces it. An assignment with an `actor` answers for that actor alone and takes precedence over the assignment for the action without one. The assignment is saved at `/mod/auth/authorizers` and lives through a restart. An authorizer named in `auth.yaml` replaces the assignment of the same key at every start.

An `astral://` endpoint whose authority is the `actor` is refused: an authority asked whether it may act would approve itself. The node does not check that `action` names a known type.

An `action` that names a [reserved type](../README.md#reserved-types), a power of the user, is refused, for every actor and for one. An entry of `auth.yaml` that names one is skipped and logged, and the node starts without it.

## Authorization

Asks [`mod.auth.manage_authorizer_action`](../types/mod.auth.manage_authorizer_action.md)`{Action, TargetID}` before it reads or writes an assignment. If no row passes, it returns `error_message` `not permitted`. A name in `actor` resolves first, so a caller that no row passes receives `not permitted` and never the resolve error.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| auth | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* action (string8, required) – Object type of the action the authorizer answers for, e.g. `mod.messaging.send_message_action`.
* endpoint (string8, required) – Where the question goes. `http://` or `https://` posts the action as JSON and reads `{"allow": <bool>}` back. `astral://<identity-or-alias>:<op>` sends the action as a query to that identity. Any other scheme is refused.
* actor (string8) – Identity, as a hex public key or a name, the assignment answers for. Omitted or empty makes it answer for every actor.
* timeout (duration) – Bound on one question. Defaults to 250ms; a zero takes the default.
* token (string8) – Bearer token the node sends to an `http://` or `https://` endpoint. An `astral://` endpoint needs none: the query carries the node's identity. A token file or variable is set only in `auth.yaml`.
* in (string8) – Input format.
* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized.
* An `error_message` object if `actor` does not resolve.
* An `error_message` object reading `external authorizer: endpoint <endpoint> names no transport: expected http://, https:// or astral://` if the scheme is none of those, or one naming the fault of an `astral://` endpoint that names no authority or no op.
* An `error_message` object reading `external authorizer: <action> is decided by the node alone` if `action` names a [reserved type](../README.md#reserved-types).
* An `error_message` object reading `the authority cannot be the actor` if an `astral://` endpoint names the `actor`.
* An `error_message` object reading `resolve authority <name>: <error>` if `actor` is set and the authority of an `astral://` endpoint does not resolve.
* An `error_message` object if the assignment cannot be saved.
* An `ack` object once the assignment is saved.

A missing required argument is answered with an `error_message` reading `argument required: <names>`, as for every [`Op`](../../../core-definitions/op.md).

## Examples

```shellsession
$ astral-query auth.set_authorizer -action mod.messaging.send_message_action -endpoint http://127.0.0.1:8081/internal/authorize -token s3cret -out json
{"Type":"ack","Object":null}
```

For one actor, through an authority on the astral network:

```shellsession
$ astral-query auth.set_authorizer -action mod.messaging.send_message_action -actor alice -endpoint astral://telepathy:auth.authorize -timeout 1s -out json
{"Type":"ack","Object":null}
```
