# mod.auth.authorizer_assignment

An external authorizer the node asks about one action type, after its modules and the contract chain have not allowed it ([auth, External authority](../README.md#external-authority)). [`auth.set_authorizer`](../ops/auth.set_authorizer.md) and [`auth.add_authorizer`](../ops/auth.add_authorizer.md) save one, and [`auth.list_authorizers`](../ops/auth.list_authorizers.md) sends them.

A nil `Actor` makes the assignment answer for every actor. Assignments with an `Actor` answer for that actor alone and take precedence over those without. `Action`, `Actor` and `Endpoint` together key an assignment. One `Action` and `Actor` may have several, and then one yes is enough.

## Fields

* Action (string8) – Object type of the action the authorizer answers for. The node asks no authorizer about a [reserved type](../README.md#reserved-types).
* Actor (identity, optional) – The actor the assignment answers for. Nil is every actor.
* Endpoint (string8) – `http://` or `https://` URL the action is posted to as JSON, or `astral://<identity-or-alias>:<op>` for a query to an identity.
* Timeout (duration) – Bound on one question. Zero takes the node's default, 250ms.
* TokenFile (string8) – Path of a file that holds the bearer token for an HTTP endpoint. Set in `auth.yaml` only.
* TokenEnv (string8) – Name of an environment variable that holds the bearer token. Set in `auth.yaml` only.
* TokenValue (string8) – The bearer token itself. An assignment carries at most one of `TokenFile`, `TokenEnv` and `TokenValue`. [`auth.list_authorizers`](../ops/auth.list_authorizers.md) leaves it empty.

In JSON a nil `Actor` is `null` and `Timeout` is a number of nanoseconds.

## Example

```json
{
  "Type": "mod.auth.authorizer_assignment",
  "Object": {
    "Action": "mod.messaging.send_message_action",
    "Actor": null,
    "Endpoint": "http://127.0.0.1:8081/internal/authorize",
    "Timeout": 0,
    "TokenFile": "",
    "TokenEnv": "",
    "TokenValue": ""
  }
}
```
