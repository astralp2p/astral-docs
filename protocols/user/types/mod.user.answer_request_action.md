# mod.user.answer_request_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to call [`user.answer_request`](../ops/user.answer_request.md):
to answer a request in SwarmState with a key of this node, its own or the
user's. When evaluating the request the auth module matches a permit to the
action by object type.

[`user.answer_request`](../ops/user.answer_request.md) asks for it for the
caller. Two handlers decide it, and only for a query that originates on this
node: a query over a link and a query from an MCP agent are refused.

* The user module allows this node and the swarm user.
* The sys module allows the node's [manager](../../sys/README.md#manager).

Both handlers are node-local, so no contract chain passes the permit on. The
action grants no power over a request. It lets the caller ask for an answer, and
the power that decides the answer is the signer's: the approve action of the
request's kind is checked for the key that signs, this node or the user, never
for the caller.

No request for permits may ask for this action
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

A permit carrying constraints is refused. This action evaluates no constraint.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

This action carries no extra fields of its own beyond the embedded
`mod.auth.action`. In JSON the embedded action's fields appear directly in the
`Object` value, not under an `Action` key.

## Example

```json
{
  "Type": "mod.user.answer_request_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
