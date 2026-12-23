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

In JSON, `Icon` is base64, and an absent or `null` `Icon` means none.

The request asks for no [`VFS`](../../vfs/README.md): the app creates its own by
[using it](../../vfs/README.md#creation).

## Example

```json
{
  "Type": "mod.apphost.register_request",
  "Object": {
    "Name": "smithd",
    "Icon": null
  }
}
```
