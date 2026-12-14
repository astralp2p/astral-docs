# mod.apphost.custom_request

The unsigned body of an app request: a yes or no that an app this node hosts
asks of the approvers its `Approver` level names, about a payload that only the
app reads. An app is no swarm member and cannot sign an entry, so FiledBy, the
app's host, files the request and signs it. Wrap it in
[`mod.apphost.signed_custom_request`](mod.apphost.signed_custom_request.md)
before storing or propagating it.

[`apphost.request_approval`](../ops/apphost.request_approval.md) files it for the
app that calls. An approver answers it with
[`user.answer_request`](../../user/ops/user.answer_request.md), with a
[`mod.user.signed_approval`](../../user/types/mod.user.signed_approval.md) or a
[`mod.user.signed_decline`](../../user/types/mod.user.signed_decline.md), as
[`mod.apphost.approve_custom_request_action`](mod.apphost.approve_custom_request_action.md)
allows. The host then closes the request with a
[`mod.apphost.custom_request_result`](mod.apphost.custom_request_result.md),
its result, and tells the app the outcome ([apphost, App
requests](../README.md#app-requests)).

`DisplayText` is the only content an approver reads. It is the app's own claim,
and no one verifies it. Without it the approver sees only the `App` identity,
with the app's registered name when the node knows it, and the size and hash of
the payload. An app that needs a person's real decision sets `DisplayText`.
Every member keeps the request for good, so neither field holds a secret.

SwarmState admits it once FiledBy is a member of the swarm and the body is well
formed: a nonzero FiledBy and App, an `Approver` of `user` or `manage_swarm`, a
`DisplayText` of at most 120 printable ASCII bytes, a `Payload` of at most 1024
bytes, and a `Timeout` after `FiledAt` and at most 1 hour after it. SwarmState
reads no clock: an expired request is admitted too.

## Fields

* FiledBy (identity) – The node that hosts the app, files the request and signs it. A swarm member.
* App (identity) – The app that asks, as its host claims. [`user.answer_request`](../../user/ops/user.answer_request.md) approves only a request whose host issued the app a [hosted_app contract](mod.apphost.hosted_app_action.md) that SwarmState holds.
* Approver ([mod.apphost.approver_level](mod.apphost.approver_level.md)) – Who may answer the request.
* DisplayText (string8) – One line the approver reads, at most 120 printable ASCII bytes. Empty for none. Unverified.
* Payload (bytes16) – The app's opaque content, at most 1024 bytes.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It is after FiledAt and at most 1 hour after it; a new request defaults to exactly 1 hour after FiledAt.

The signable text is one ASCII line of at most 128 bytes:

```
App request needs <level> from app <app> body <16 hex>
```

`<level>` is the `Approver` word, or `invalid` for a level outside the two.
`<16 hex>` is the first 8 bytes of the SHA-256 of `Payload`, in lowercase hex.
`DisplayText` stays out of the text, since the app wrote it; a text signature
still covers it and the payload.

## Example

```json
{
  "Type": "mod.apphost.custom_request",
  "Object": {
    "FiledBy": "031b84c5567b126440995d3ed5aaba0565d71e1834604819ff9c17f5e9d5dd078f",
    "App": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
    "Approver": "manage_swarm",
    "DisplayText": "Let notes share the shopping list with the family?",
    "Payload": "AAECAwQFBgcICQoLDA0ODw==",
    "FiledAt": "2026-12-09T10:00:00Z",
    "Timeout": "2026-12-09T11:00:00Z"
  }
}
```
