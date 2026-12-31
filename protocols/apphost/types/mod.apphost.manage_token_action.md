# mod.apphost.manage_token_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
create, list and delete the access tokens of any identity. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`apphost.create_token`](../ops/apphost.create_token.md),
[`apphost.list_tokens`](../ops/apphost.list_tokens.md) and
[`apphost.delete_token`](../ops/apphost.delete_token.md) ask it for the caller, each once, before
they touch a token.

It is allowed for the node's user and for the node, and for the node's
[manager](../../sys/README.md#manager) when the query originates on this node. A query over a
link or from an MCP agent does not pass the manager. No other identity holds it, an app this node
hosts included.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* IdentityID (identity) – The identity whose tokens the operation touches. Nil when the operation names none: `apphost.delete_token` names a token and no identity, and `apphost.list_tokens` without `identity` lists every token.

In JSON the embedded check's fields appear directly in the `Object` value, beside `IdentityID`,
not under a `Check` key. A nil `IdentityID` is `null`.

## Example

```json
{
  "Type": "mod.apphost.manage_token_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "IdentityID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
