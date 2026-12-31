# mod.auth.constrained_action

A question to an external authorizer: may the actor of `Action` take it, and lend it under
`Constraints`? The node sends it in place of the bare action when clauses on the way to that actor
carry constraints the node does not judge, which are those of an
[action of an app](../README.md#actions-of-an-app)
([auth, External authority](../README.md#external-authority)).

It is a question and not an action: no clause names it, and
[`auth.authorize`](../ops/auth.authorize.md) refuses it.

An authorizer answers yes only when it allows the action to the actor and the action satisfies every
bundle. It answers no when it does not know the type of a constraint.

## Fields

* Action (object) – The action, with the identity the question is about in its `Check`.
* Constraints ([]bundle) – The `Constraints` of each clause on the way that carries any, the clause nearest the caller first.

## Example

```json
{
  "Type": "mod.auth.constrained_action",
  "Object": {
    "Action": {
      "Type": "wiki.edit_page_action",
      "Object": {
        "Check": {
          "Nonce": "a1b2c3d4e5f60718",
          "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
        },
        "Page": "home"
      }
    },
    "Constraints": [
      [{"Type": "wiki.page_limit", "Object": {"Prefix": "ho"}}]
    ]
  }
}
```
