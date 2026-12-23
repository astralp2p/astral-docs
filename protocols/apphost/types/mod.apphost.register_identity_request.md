# mod.apphost.register_identity_request

The unsigned body of a request for a new app identity on the node FiledBy, the
app's host. FiledBy signs it, because the app has no identity yet. Wrap it in
[`mod.apphost.signed_register_identity_request`](mod.apphost.signed_register_identity_request.md)
before storing or propagating it.

[`apphost.register`](../ops/apphost.register.md) files it for the app
that calls. An approver that auth allows approves it with
[`user.answer_request`](../../user/ops/user.answer_request.md), as described for
[`mod.apphost.approve_app_registration_action`](mod.apphost.approve_app_registration_action.md).
The host then mints the identity of the app and signs its hosting contract to
the app, which names the entry ID of the signed request as its `RequestID`. That
contract fulfils the request
([`mod.user.request_status`](../../user/types/mod.user.request_status.md)).

SwarmState admits it once FiledBy is a member of the swarm.

## Fields

* FiledBy (identity) – Identity of the node that hosts the app, files the request and signs it.
* Name (string8) – The name the app gave itself. A display field for the approver; the host does not verify it.
* Icon (object_id, optional) – The ID of the object that holds the bytes of the icon the app sent, absent when it sent none. A display field for the approver; the host does not verify it. FiledBy stores the object, and SwarmState carries the ID alone, so another node reads the icon from FiledBy with [`objects.read`](../../objects/ops/objects.read.md).
* Origin (string8) – The web origin of the caller, empty for a local IPC caller. A display field for the approver; the host copies it from the call and does not verify it.
* RegistrantHash (bytes8) – The SHA-256 of the nonce the registrant passed to `apphost.register`, empty when it passed none. A later call that presents the same nonce re-attaches to the request. A call without a nonce never re-attaches. The request holds the hash, never the nonce, because every member reads the request.
* RequestsVFS (bool) – The `Vfs` of the [`mod.apphost.register_request`](mod.apphost.register_request.md), with its default resolved. The host creates no [`VFS`](../../vfs/README.md) at registration, whatever the value.
* RequestsEvaluator (bool) – Whether the registration asks to name the app the [evaluator](../../vfs/README.md#evaluator) of its own identity, which answers for every VFS of the app, with the default resolved. It is false when RequestsVFS is false.
* FiledAt (time) – Time the request was filed.
* Timeout (time) – Time after which the request can no longer be answered. It
  is after FiledAt and at most 1 hour after it; a new request defaults to
  exactly 1 hour after FiledAt.

The signable text is one ASCII line:

```
<filed by> asks to register an app until <YYYY-MM-DD hh:mm:ss>
```

The time is Timeout in UTC, to the second; a fraction of a second is dropped.
Name and Origin stay out of the text, because each holds up to 255 bytes of any
text, and a text signature still covers them.

## Example

```json
{
  "Type": "mod.apphost.register_identity_request",
  "Object": {
    "FiledBy": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Name": "notes",
    "Icon": null,
    "Origin": "https://notes.example",
    "RegistrantHash": "XvSuBgVxxq1dvwdDvJ7iTiiyu8WmxJcrS513p7hhuyo=",
    "RequestsVFS": true,
    "RequestsEvaluator": false,
    "FiledAt": "2026-12-09T10:00:00Z",
    "Timeout": "2026-12-09T11:00:00Z"
  }
}
```
