# mod.user.file_expel_request_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to file
a request to expel an identity from the swarm. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.file_expel_request`](../ops/user.file_expel_request.md) asks for it for the caller.

The action is passed for the swarm user, this node and the node's
[manager](../../sys/README.md#manager). It grants no expulsion: the request waits for the user to
approve it ([`mod.user.expel_node_action`](mod.user.expel_node_action.md)).

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* SubjectID (identity) – The identity the request asks to expel.

In JSON the embedded check's fields appear directly in the `Object` value, beside `SubjectID`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.user.file_expel_request_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "SubjectID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
