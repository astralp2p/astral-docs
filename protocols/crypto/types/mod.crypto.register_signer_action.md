# mod.crypto.register_signer_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
claim one key on a [`crypto.register_signer`](../ops/crypto.register_signer.md)
binding. The operation submits the action once for each distinct key. A clause for it takes no
constraints and covers every key, and no [chain root](../../auth/README.md#chain-roots) answers it,
so a contract that names it grants only what the
[external authority](../../auth/README.md#external-authority) allows its issuer.

The action grants no signature and no right to act as the key's identity. A
holder sees what is sent for signing under the keys it claims, and may refuse it.
The node verifies every signature a holder returns.

The user is allowed any key. The node is allowed none: no authorizer passes the action for the
node identity, so a contract the node issues, a hosting contract that carries the clause
among them, grants nothing unless the external authority allows the node the action. The node's
[manager](../../sys/README.md#manager) is allowed any key while the node is `unclaimed`, through
its own row: in key mode of [`user.bootstrap`](../../user/ops/user.bootstrap.md), a binding of
the user's key signs the claim. That row ends with the claim. After the claim no
request gives an app the action: one filed through
[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md) is never approved, and the
user, with `as=user`, and a
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) node both answer `no power`
([user, App grants](../../user/README.md#app-grants)). Without the external authority, which
answers for the app itself and for the issuer of a contract to it, an app is refused. The operation checks the action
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
