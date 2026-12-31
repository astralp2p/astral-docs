# mod.auth.check

The base object embedded by every role and every action. It identifies one authorization
question and the identity it is about. Concrete types embed `mod.auth.check` and add their
own fields.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about: the caller of the operation.

A concrete type (e.g. `mod.shell.sudo_action`, `mod.user.swarm_member_role`) carries these
fields plus any of its own. When the node evaluates a contract, it matches a
[clause](mod.auth.clause.md) to the question by object type. A type that evaluates constraints
checks the clause's `Constraints` bundle; a type that evaluates none refuses a clause that carries one.

The auth module refuses every question whose `ActorID` is the anonymous identity, the zero
identity that `anyone` and the empty name resolve to. The anonymous identity is not a party,
so no authorizer, contract or external authority grants it a role or an action.

In JSON the fields of the embedded check appear directly in the `Object` value of a
concrete type compiled into the node, not under a `Check` key.

A type that an app registers is an action when its blueprint has a field named `Check` of this type
([auth, Actions of an app](../README.md#actions-of-an-app)). In JSON that check stands under the
`Check` key. The binary encoding is the same as that of an embedded check in first place.

## Example

```json
{
  "Type": "mod.auth.check",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
