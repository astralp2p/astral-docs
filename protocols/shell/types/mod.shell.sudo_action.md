# mod.shell.sudo_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
act as another identity. No chain root answers it, so a contract that names it grants nothing ([auth, Chain roots](../../auth/README.md#chain-roots)). The auth module's authorizer allows the action when the actor and `AsID` are the
same identity. The sys module adds one row: the node's [manager](../../sys/README.md#manager)
passes it when `AsID` is this node and the query originates on this node, in every node state.
The node's other callers, the user included, act as themselves only. A manager that routes a
query as the node holds everything the node holds, so the row gives the manager the node's whole
authority on this node, and on a peer's node as far as the node's roles reach.

The action gates every operation that takes one identity's authority for
another: the `as` argument of `shell.shell`, the `key` argument of
`crypto.sign_hash` and `crypto.sign_text`, the issuer and the subject of
`auth.sign_contract`, and an apphost guest binding its session to an identity.

An [`Identity`](../../../core-definitions/identity.md) is a public key, so
signing under another party's key is that party acting rather than a capability
of its own, and the signing operations name this action instead of one of their
own. A signature outlives the node's decision to produce it: it verifies on
every node for as long as the key lives, so a contract or grant signed under a
key the caller does not hold is genuine rather than merely accepted.

The authorizer refuses the zero identity as `AsID`. No chain root answers the action, and the node
asks no external authority about it ([auth, Reserved types](../../auth/README.md#reserved-types)), so no
identity acts as another through a grant: the actor acts as itself, and only the manager acts
as the node, with all the node's authority.

## Fields

* Nonce (nonce64) – Random identifier for this action instance.
* ActorID (identity) – Identity of the caller performing the action.
* AsID (identity) – The identity the actor asks to act as.

In JSON the fields of the embedded [`mod.auth.check`](../../auth/types/mod.auth.check.md)
appear directly in the `Object` value, beside `AsID`.

## Example

```json
{
  "Type": "mod.shell.sudo_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AsID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
