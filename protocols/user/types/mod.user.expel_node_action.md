# mod.user.expel_node_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to sign
an expulsion of a node from the swarm. No chain root answers it, so a contract that names it grants nothing ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.expel`](../ops/user.expel.md) asks for it for the caller. [`user.answer_request`](../ops/user.answer_request.md)
asks for it for the signer, the node or the user that `as` names, when it approves an expel request
([`mod.user.expel_request`](mod.user.expel_request.md)); `SubjectID` is the request's `Subject`.

The action is passed for the user alone. A swarm manager does not expel, and neither do the node
and the node's manager: the user key signs every expulsion.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* SubjectID (identity) – The node the expulsion bans.

In JSON the embedded check's fields appear directly in the `Object` value, beside `SubjectID`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.user.expel_node_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "SubjectID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
