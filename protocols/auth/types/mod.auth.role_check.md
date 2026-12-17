# mod.auth.role_check

The base object embedded by every role. It is a [`mod.auth.check`](mod.auth.check.md) that also
names the action the role is asked for.

The authorizer of an action that a role backs asks the role for the actor of the action and
puts the action in `AuthorizesFor`, so a contract's clause and the node's authorizers see
what the role is asked for. A role carries no other field.

A clause for a role carries no constraints, and a role that carries a constraints bundle is
refused.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for. `null` when the role is
  asked for itself, as [`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md) does.

In JSON `Nonce` and `ActorID` appear directly in the `Object` value, beside `AuthorizesFor`.

## Example

```json
{
  "Type": "mod.user.swarm_member_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": {
      "Type": "mod.nodes.resolve_endpoints_action",
      "Object": {
        "Nonce": "a1b2c3d4e5f60718",
        "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
      }
    }
  }
}
```
