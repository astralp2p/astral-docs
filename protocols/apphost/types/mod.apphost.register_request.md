# mod.apphost.register_request

The registration an app sends to
[`apphost.register`](../ops/apphost.register.md) as the channel's input object.
The host files it as a
[`mod.apphost.signed_register_identity_request`](mod.apphost.signed_register_identity_request.md),
which adds the caller's web origin and the SHA-256 of the call's `nonce`
argument.

The request asks for no clauses. Registration gives the app the
[`mod.apphost.hosted_identity_role`](mod.apphost.hosted_identity_role.md) contract
from its host alone, and the app asks for actions with
[`apphost.request_contract`](../ops/apphost.request_contract.md).

## Fields

* Name (string8) – The name the app gives itself. The node does not verify it.
* Vfs (bool, optional) – `true` asks the node to create the
  [`VFS`](../../vfs/README.md) of the new identity, `false` registers the app
  without one. Absent means `true`.
* Evaluator (bool, optional) – `true` names the app the
  [evaluator](../../vfs/README.md#evaluator) of its own VFS, with the endpoint
  `astral://<app identity>:vfs.authorize`; `false` leaves the evaluator empty.
  Absent means `true`. Without a VFS it has no effect.
* Attachments (bytes16) – Objects the app presents itself with, such as its
  icon: a [`Bundle`](../../../core-definitions/bundle.md) in its
  [`Canonical`](../../../topics/codec.md) encoding, empty for none. At most
  65535 bytes. The node stores the bytes as one object. It neither interprets nor
  verifies them, so an object of a type the node does not know changes nothing.

In JSON, an absent or `null` `Vfs` or `Evaluator` means `true`. The binary
encoding writes a presence flag before each of the two fields, so a binary
encoder always writes the flag, and a cleared flag means `true`.

In JSON, `Attachments` is base64, and an absent or `null` `Attachments` means
none. The binary encoding always writes its length.

An app that names itself the evaluator serves `vfs.authorize`. An app that
does not serve it registers with `Evaluator` false, because every read or
write the built-in rules refuse otherwise waits for the question to time out.

## Example

```json
{
  "Type": "mod.apphost.register_request",
  "Object": {
    "Name": "smithd",
    "Vfs": true,
    "Evaluator": false,
    "Attachments": null
  }
}
```
