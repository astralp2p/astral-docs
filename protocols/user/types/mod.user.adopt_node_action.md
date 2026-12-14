# mod.user.adopt_node_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to bring a node into the swarm with
[`user.adopt`](../ops/user.adopt.md). When evaluating the request the auth
module matches a permit to the action by object type.

`user.adopt` asks for it, with the node to bring in as Subject. The handler is
node-local: it allows the actor of the request itself, at the first hop, and
nothing else ([auth, Authority in a swarm](../../auth/README.md#authority-in-a-swarm)).
It allows three actors, on a node with an active contract:

* the node itself;
* the node's [manager](../../sys/README.md#manager);
* the user.

Neither a Membership nor a management contract carries it, and no contract
passes it on, so a node that holds ManageSwarm does not hold it on another
node, and a contract the user signs that names it grants nothing. The action
decides who may start an adoption, not who signs the Membership. When the
caller is the user, the user key signs, as for every join. When the caller is
the node or its manager and the node holds
[ManageSwarm](mod.user.manage_swarm_action.md), the node signs the Membership
with its node key as the issuer ([user, Joins](../README.md#joins)).

Subject declares the noun a call touches. It is not evaluated. A permit
carrying constraints is refused, so honouring a narrowed permit would grant it
in full.

No request for permits may ask for this action
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* Subject (identity) – Identity of the node to bring into the swarm.

In JSON the embedded action's fields appear directly in the `Object` value,
beside `Subject`, not under an `Action` key.

## Example

```json
{
  "Type": "mod.user.adopt_node_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Subject": "037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590"
  }
}
```
