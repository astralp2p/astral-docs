# mod.user.approve_contract_request_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission
for the actor to approve a
[`mod.user.signed_contract_request`](mod.user.signed_contract_request.md). No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.answer_request`](../ops/user.answer_request.md) asks for it for the
signer, the node or the user that `as` names, when it answers a contract
request, `approve` or `decline`. A swarm manager node asks for it for itself when
it answers a request on its own. The user module's authorizer passes the user and every node
that holds the [swarm manager](mod.user.swarm_manager_role.md) role, when all of these hold:

* The actor did not file the request.
* The request's filer holds an active membership.
* Each clause of the request is an action that a request may ask for
  ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)), and a chain
  root answers it for the actor as issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).
  The actor roots no other clause.

It also passes the user and every holder of the [swarm trusted member](mod.user.swarm_trusted_member_role.md)
role, a swarm manager among them, when each clause names an
[action of an app](../../auth/README.md#actions-of-an-app) that this node knows and the request's
filer holds an active membership. The actor may have filed the request. No node approves such a
request on its own.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* RequestID (object_id) – Entry ID of the stored request to approve.

In JSON the embedded check's fields appear directly in the `Object` value, not
under a `Check` key.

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
