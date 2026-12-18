# mod.user.adopt_node_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to sign
the Membership of a node, which brings the node into the swarm with the powers named. No chain root answers it, so a contract that names it grants nothing ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.adopt`](../ops/user.adopt.md) asks for it for the caller. [`user.answer_request`](../ops/user.answer_request.md)
asks for it for the signer, the node or the user that `as` names, when it answers a join request
([`mod.user.join_request`](mod.user.join_request.md)): `NodeID` is the request's `Joiner` and `Powers` the
roles its `Powers` words name.

The action is passed for the user, and for a holder of the
[swarm manager](mod.user.swarm_manager_role.md) role, but never when `Powers` holds
`mod.user.swarm_manager_role`: only the user makes a manager. A manager node, which holds the role
through its own Membership, may therefore adopt a node with no power or with
`mod.user.swarm_trusted_member_role` alone.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* NodeID (identity) – The node the Membership is for.
* Powers ([][string8](../../../primitive-types/string8.md)) – The power roles the Membership grants, each an object type: `mod.user.swarm_manager_role` or `mod.user.swarm_trusted_member_role`. Empty when the node gets the swarm member role alone. [`user.adopt`](../ops/user.adopt.md) and [`user.join`](../ops/user.join.md) name the same powers by the words `manage_swarm` and `manage_user_data` ([user, Powers](../README.md#powers)).

In JSON the embedded check's fields appear directly in the `Object` value, beside `NodeID` and
`Powers`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.user.adopt_node_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "NodeID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Powers": ["mod.user.swarm_trusted_member_role"]
  }
}
```
