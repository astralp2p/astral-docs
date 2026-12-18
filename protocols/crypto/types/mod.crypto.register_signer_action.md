# mod.crypto.register_signer_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
claim one key on a [`crypto.register_signer`](../ops/crypto.register_signer.md)
binding. The operation submits the action once for each distinct key. It is a
[grantable action](../../auth/README.md#kinds-of-type): a contract may carry it, and an app may
request it. A clause takes no constraints and covers every key.

The action grants no signature and no right to act as the key's identity. A
holder sees what is sent for signing under the keys it claims, and may refuse it.
The node verifies every signature a holder returns.

The user and the node are allowed any key. The node's
[manager](../../sys/README.md#manager) is allowed any key while the node is `unclaimed`: in
key mode of [`user.bootstrap`](../../user/ops/user.bootstrap.md), a binding of the user's
key signs the claim. The rule ends with the claim, except for a manager whose
[`ContractPermits`](../../sys/ops/sys.register_manager.md) carry this action: the node signs
its hosting contract with the clause, and the manager then holds the action for every key in
every node state. After the claim an app holds the action
through a contract: a hardware-signer app asks for it with
[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md), and the user, or a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role, grants it by approving the request
([user, App grants](../../user/README.md#app-grants)). Without a
contract, or the external authority, an app is refused. The operation checks the action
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
