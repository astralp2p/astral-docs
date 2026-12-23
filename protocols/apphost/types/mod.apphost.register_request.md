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
* Icon (bytes16) – The bytes of the app's icon, an image file, empty for none.
  At most 65535 bytes. The node stores them as one object and neither reads nor
  verifies them.
* Vfs (bool, optional) – `false` leaves the evaluator empty, whatever `Evaluator`
  says. Absent means `true`. The node creates no [`VFS`](../../vfs/README.md) at
  registration, whatever the value: the app creates its own by
  [using it](../../vfs/README.md#creation).
* Evaluator (bool, optional) – `true` names the app the
  [evaluator](../../vfs/README.md#evaluator) of its own identity, which answers for
  every VFS of the app, with the endpoint
  `astral://<app identity>:vfs.authorize`; `false` leaves the evaluator empty.
  Absent means `true`.

In JSON, `Icon` is base64, and an absent or `null` `Icon` means none.

In JSON, an absent or `null` `Vfs` or `Evaluator` means `true`. The binary
encoding writes a presence flag before each of the two fields, so a binary
encoder always writes the flag, and a cleared flag means `true`.

An app that names itself the evaluator serves `vfs.authorize`. An app that
does not serve it registers with `Evaluator` false, because every read or
write the built-in rules refuse otherwise waits for the question to time out.

## Example

```json
{
  "Type": "mod.apphost.register_request",
  "Object": {
    "Name": "smithd",
    "Icon": null,
    "Vfs": true,
    "Evaluator": false
  }
}
```
