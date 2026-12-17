# mod.crypto.register_signer_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
claim one key on a [`crypto.register_signer`](../ops/crypto.register_signer.md)
binding. The operation submits the action once for each distinct key. It is not a grantable
action: no contract carries it.

The action grants no signature and no right to act as the key's identity. A
holder sees what is sent for signing under the keys it claims, and may refuse it.
The node verifies every signature a holder returns.

The user and the node are allowed any key. The node's
[manager](../../sys/README.md#manager) is allowed any key while the node is `unclaimed`: in
key mode of [`user.bootstrap`](../../user/ops/user.bootstrap.md), a binding of the user's
key signs the claim. The rule ends with the claim. After the claim, no app holds the action
without the external authority: the action is not grantable, so a contract never carries it. The operation checks the action
at admission only, so a binding opened before the claim serves until its
channel closes.

`crypto.register_signer` refuses the node identity before it submits the action, so the node
never claims a key.

## Fields

* Nonce (nonce64) – Random identifier for this action instance.
* ActorID (identity) – Identity of the caller performing the action.
* Key ([`mod.crypto.public_key`](mod.crypto.public_key.md)) – The key the actor claims.

In JSON the fields of the embedded [`mod.auth.check`](../../auth/types/mod.auth.check.md)
appear directly in the `Object` value, beside `Key`.

## Example

```json
{
  "Type": "mod.crypto.register_signer_action",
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
