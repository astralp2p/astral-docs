# mod.user.admin_swarm_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to change what the swarm is: which nodes belong to it. When evaluating the request the auth module matches a permit
to the action by object type.

[`user.expel`](../ops/user.expel.md) and
[`user.introduce`](../ops/user.introduce.md) ask for it, with the node the call
acts on as Subject. [`user.adopt`](../ops/user.adopt.md) asks for
[`mod.user.adopt_node_action`](mod.user.adopt_node_action.md) instead. The handler allows the user identity, and every node that
holds [ManageSwarm](mod.user.manage_swarm_action.md) other than this node. A
Membership alone does not carry it. This node does not hold it as itself
through its own ManageSwarm, since a local caller carrying no identity is
routed as the node's own identity. The handler is not node-local, so a contract
the user or a holder signs may pass the permit on through the ordinary walk
([auth, Authority in a swarm](../../auth/README.md#authority-in-a-swarm)).

Subject declares the noun a call touches. It is not evaluated. A
permit carrying constraints is refused, so honouring a narrowed permit would
grant it in full.

No request for permits may ask for this action
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* Subject (identity) – Identity of the node the call acts on: the node to expel or to meet. Absent when the call names no node.

In JSON the embedded action's fields appear directly in the `Object` value,
beside `Subject`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.user.admin_swarm_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Subject": "037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590"
  }
}
```
