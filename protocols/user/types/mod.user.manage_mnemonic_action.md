# mod.user.manage_mnemonic_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to read
and forget the user's mnemonic, the BIP-39 words that [`user.bootstrap`](../ops/user.bootstrap.md)
stored. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.mnemonic`](../ops/user.mnemonic.md) and [`user.forget_mnemonic`](../ops/user.forget_mnemonic.md)
ask for it for the caller.

The action is passed for the node's user and for the node's [manager](../../sys/README.md#manager),
and only for a query that originates on this node: a query over a link and a query from an MCP agent
are refused. The node's own identity is not passed: the words are the user's key.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.user.manage_mnemonic_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
