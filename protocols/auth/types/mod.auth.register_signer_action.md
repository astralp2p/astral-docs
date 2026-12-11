# mod.auth.register_signer_action

A [`mod.auth.action`](mod.auth.action.md) requesting permission for the actor to
claim one key on a [`crypto.register_signer`](../../crypto/ops/crypto.register_signer.md)
binding. The operation submits the action once for each distinct key.

The action grants no signature and no right to act as the key's identity. A
holder sees what is sent for signing under the keys it claims, and may refuse it.
The node verifies every signature a holder returns.

A permit for this action carries no constraints. A permit whose `Constraints`
bundle is non-empty is refused rather than granted in full.

Two rules allow this action, and nothing else does:

* While the node is `unclaimed`, the node's
  [manager](../../sys/README.md#manager) holds it for any key. In key mode of
  [`user.bootstrap`](../../user/ops/user.bootstrap.md), a binding of the user's
  key signs the claim. The rule answers for the manager alone, so no contract
  chain extends it, and it ends with the claim. The operation checks the action
  at admission only, so a binding opened before the claim serves until its
  channel closes.
* This node allows the action as the issuer of a contract it signed. The
  subject of a contract this node signed with this permit holds the action
  for any key: the app link that answers the app's
  [`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md),
  or the contract
  [`sys.register_manager`](../../sys/ops/sys.register_manager.md) signs for
  the manager. No permit for the action names a key.

This node never claims a key: `crypto.register_signer` refuses the node
identity before it submits the action.

## Fields

* Action ([`mod.auth.action`](mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* Key ([`mod.crypto.public_key`](../../crypto/types/mod.crypto.public_key.md)) – The key the actor claims.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.auth.register_signer_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Key": {
      "Key": "Anm+Zn753LusVaBilc6HCwcCm/zbLc4o2VnygVsW+BeY",
      "Type": "secp256k1"
    }
  }
}
```
