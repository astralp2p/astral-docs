# mod.user.approve_contract_request_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to approve a
[`mod.user.signed_contract_request`](mod.user.signed_contract_request.md). When
evaluating the request the auth module matches a permit to the action by object
type.

[`user.answer_request`](../ops/user.answer_request.md) asks for it for the
caller when it answers a contract request, `approve` or `decline`. A node that
holds [ManageSwarm](mod.user.manage_swarm_action.md) asks for it for itself
when it answers a request on its own. The handler allows the user and every
node that holds ManageSwarm, when all of these hold:

* The actor did not file the request.
* The request's filer holds a Membership in force.
* Each permit of the request is one that a request may ask for
  ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)),
  and the actor or this node may issue its action, as the issuer of a contract
  link.

The handler is not node-local, so the user or a node that holds ManageSwarm may
pass the permit on with a contract that names the action.

A second handler, node-local, allows this node's appointed [manager](../../sys/README.md#manager), for a query that originates on
this node. The manager holds the action by appointment, and no contract passes
that on. Its answer is signed with the node key or the user key, and
[`user.answer_request`](../ops/user.answer_request.md#signers) checks that
signer's own power under the handler above.

A permit carrying constraints is refused. This action evaluates no constraint.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* RequestID (object_id) – Entry ID of the stored request to approve.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.user.approve_contract_request_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
