# mod.apphost.app_request

The unsigned body of a request that an app files for itself: it asks the swarm
for a yes or no about something it names. `FiledBy` is the app, and the app is
the signer. An app is no swarm member, and the host signs the body with the key
it minted for the app when it registered it. Wrap the body in
[`mod.apphost.signed_app_request`](mod.apphost.signed_app_request.md) before
storing or propagating it.

[`apphost.raise_app_request`](../ops/apphost.raise_app_request.md) files it for
the app that calls. The user, or a node that auth allows
[`mod.user.manage_swarm_action`](../../user/types/mod.user.manage_swarm_action.md),
answers it with
[`user.answer_request`](../../user/ops/user.answer_request.md), signing as that
node or as the user: a
[`mod.user.signed_approval`](../../user/types/mod.user.signed_approval.md) or a
[`mod.user.signed_decline`](../../user/types/mod.user.signed_decline.md). The
app reads its outcome from those answers ([apphost, App
requests](../README.md#app-requests)). Nothing ends the request, so it is never
`fulfilled` ([`mod.user.request_status`](../../user/types/mod.user.request_status.md)).

`Intent` is the app's own word for what it asks, and no one verifies it. Every
member keeps the request for good, so `Intent` holds no secret.

## Admission

The app is not a member, so the request is not anchored on a membership.
SwarmState admits it when all of these hold:

* The signature verifies against `FiledBy`.
* The body is well formed: a non-nil `FiledBy` and `Subject`, an `Intent` of 1
  to 64 printable ASCII bytes, and a `Timeout` after `FiledAt` and at most 1 hour
  after it. SwarmState reads no clock, so an expired request is admitted too.
* The set holds the app's registration contract: a
  [`mod.nodes.relay_for_action`](../../nodes/types/mod.nodes.relay_for_action.md)
  contract issued by `FiledBy` to a swarm member.

Until the set holds that contract, the request is `NotYet`: held, and added
again as the set grows ([user, Admission](../../user/README.md#admission)).
Admission reads only the entry's bytes and the set, so every node that runs the
same build with the same modules admits the same requests.

## Fields

* FiledBy (identity) – The app that raises the request, and its signer.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It is after FiledAt and at most 1 hour after it. [`apphost.raise_app_request`](../ops/apphost.raise_app_request.md) sets it to exactly 1 hour after FiledAt.
* Subject (identity) – Any identity the request concerns, another app included.
* Intent (string8) – What the app asks for, at most 64 printable ASCII bytes. Unverified.

The signable text is one ASCII line:

```
<filed by> asks for <intent> for <subject>
```

## Example

```json
{
  "Type": "mod.apphost.app_request",
  "Object": {
    "FiledBy": "024d4b6cd1361032ca9bd2aeb9d900aa4d45d9ead80ac9423374c451a7254d0766",
    "FiledAt": "2026-12-16T10:00:00Z",
    "Timeout": "2026-12-16T11:00:00Z",
    "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Intent": "share-list"
  }
}
```
