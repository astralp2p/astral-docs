# mod.auth.ask_authorization_action

A [`mod.auth.check`](mod.auth.check.md) requesting permission for the actor to ask this node whether
an identity may take an action. [`auth.authorize`](../ops/auth.authorize.md) submits it, once, for
its caller, before it reads the question. No chain root answers it, so a contract that names it grants only what the [external authority](../README.md#authority) allows its issuer ([auth, Chain roots](../README.md#chain-roots)).

The action is allowed for the node's user, the node, and a holder of the
[hosted identity](../../apphost/types/mod.apphost.hosted_identity_role.md) role. It names no
action and no identity: a holder may ask about every one. A holder can so learn what other identities
may do on this node.

## Fields

* Nonce (nonce64) – Random identifier for this action instance.
* ActorID (identity) – Identity of the caller performing the action.

In JSON the fields of the embedded [`mod.auth.check`](mod.auth.check.md) appear directly in
the `Object` value.

## Example

```json
{
  "Type": "mod.auth.ask_authorization_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
