# mod.user.request_status

The status of a request in SwarmState. It is derived from the stored entries
and never stored itself. It is information only: answers to the request, an
approval or a decline, never change it.

The wire form is a `string8` holding the word itself. The text form is the word verbatim; JSON encodes the type as that same string. The empty word, and any word not listed below, is not a valid value.

[`user.swarm_requests`](../ops/user.swarm_requests.md) streams the status beside
each request.

## Values

| Value | Meaning |
|-------|---------|
| `fulfilled` | SwarmState holds a result of the request. A result counts after the request's Timeout too. |
| `expired` | The request's Timeout has passed, and SwarmState holds no result. |
| `open` | The request has no result, and its Timeout has not passed. |

When more than one applies, the first listed wins, so a result that arrives
after the Timeout makes the request `fulfilled`.
[User State, A request's life](../../../topics/user-state.md#a-requests-life)
draws the three values as states.

The result of a request is one entry that names the request as its `RequestID`
and has the identity the request is for as its `Subject`:

| Request | Result | Subject |
|---------|--------|---------|
| [`mod.user.signed_contract_request`](mod.user.signed_contract_request.md) | a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) | `Identity` |
| [`mod.user.signed_join_request`](mod.user.signed_join_request.md) | a `mod.auth.signed_contract`, the joiner's Membership | `Joiner` |
| [`mod.apphost.signed_register_identity_request`](../../apphost/types/mod.apphost.signed_register_identity_request.md) | a `mod.auth.signed_contract`, the app's relay contract to its host | `FiledBy` |
| [`mod.user.signed_expel_request`](mod.user.signed_expel_request.md) | a [`mod.user.signed_expulsion`](mod.user.signed_expulsion.md) | `Subject` |

An [`mod.apphost.signed_app_request`](../../apphost/types/mod.apphost.signed_app_request.md)
has no result, so it is never `fulfilled`: it stays `open` until its Timeout and
is then `expired`, whatever its answers say.

## Example

```json
{
  "Type": "mod.user.request_status",
  "Object": "open"
}
```
