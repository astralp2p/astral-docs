# mod.user.answer_request_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission
for the actor to call [`user.answer_request`](../ops/user.answer_request.md):
to answer a request in SwarmState with a key of this node, its own or the
user's. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.answer_request`](../ops/user.answer_request.md) asks for it for the
caller. Its authorizers pass the swarm user, this node and the node's
[manager](../../sys/README.md#manager), and only for a query that originates on this node: a
query over a link and a query from an MCP agent are refused.

The action grants no power over a request. It lets the caller ask for an answer, and
the power that decides the answer is the signer's: the approve action of the
request's kind is checked for the key that signs, this node or the user, never
for the caller.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

* RequestID (object_id) – Entry ID of the stored request the actor answers.

In JSON the embedded check's fields appear directly in the `Object` value, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.user.answer_request_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
