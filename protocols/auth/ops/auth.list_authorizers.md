# auth.list_authorizers

List the external authorizers assigned to action types. The operation sends one [`mod.auth.authorizer_assignment`](../types/mod.auth.authorizer_assignment.md) for each, then an `eos`. The list holds the assignments set with [`auth.set_authorizer`](auth.set_authorizer.md) and [`auth.add_authorizer`](auth.add_authorizer.md), and those named in `auth.yaml`.

A saved assignment for a [reserved type](../README.md#reserved-types) is listed, and the node never asks its authorizer.

A listed assignment never carries a token value: `TokenValue` is empty. A token file or variable is listed by name.

## Authorization

Asks [`mod.auth.manage_authorizer_action`](../types/mod.auth.manage_authorizer_action.md)`{}` before it reads an assignment. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| auth | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not authorized.
* A [`mod.auth.authorizer_assignment`](../types/mod.auth.authorizer_assignment.md) object for each assignment, in no fixed order, then an `eos` object. A node with no assignment sends the `eos` alone.

## Examples

```shellsession
$ astral-query auth.list_authorizers -out json
{"Type":"mod.auth.authorizer_assignment","Object":{"Action":"mod.messaging.send_message_action","Actor":null,"Endpoint":"http://127.0.0.1:8081/internal/authorize","Timeout":0,"TokenFile":"","TokenEnv":"","TokenValue":""}}
{"Type":"eos","Object":null}
```
