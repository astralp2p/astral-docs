# mod.user.introduce_node_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to make
this node and another member of the swarm exchange memberships. No chain root answers it, so a contract that names it grants nothing ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.introduce`](../ops/user.introduce.md) asks for it for the caller.

The action is passed for the user alone. The operation also refuses a caller the user has expelled.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* SubjectID (identity) – The node this node is introduced to.

In JSON the embedded check's fields appear directly in the `Object` value, beside `SubjectID`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.user.introduce_node_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "SubjectID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
