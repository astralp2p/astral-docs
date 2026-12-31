# mod.auth.issue_question

A question to an external authorizer: may the node `Issuer` give the app `Subject` a contract that
carries `Clause`? The node sends it to the [external authority](../README.md#external-authority) of
the type `Clause` names, before it issues a contract for an
[action of an app](../README.md#actions-of-an-app)
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

It is a question and not an action: no clause names it, and
[`auth.authorize`](../ops/auth.authorize.md) refuses it.

An authorizer answers yes only when it accepts the subject and every constraint of the clause. A yes
does not make the contract grant the action: the authority is asked about the issuer again each time
the contract is used. An authorizer that does not know this type refuses.

## Fields

* Issuer (identity) – The node that would issue the contract.
* Subject (identity) – The app that would receive it.
* Clause ([mod.auth.clause](mod.auth.clause.md)) – The clause the contract would carry, with `Delegation` 0.

## Example

```json
{
  "Type": "mod.auth.issue_question",
  "Object": {
    "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Clause": {
      "Type": "wiki.edit_page_action",
      "Constraints": [{"Type": "wiki.page_limit", "Object": {"Prefix": "ho"}}],
      "Delegation": 0
    }
  }
}
```
