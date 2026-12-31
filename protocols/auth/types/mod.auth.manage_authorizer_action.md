# mod.auth.manage_authorizer_action

A [`mod.auth.check`](mod.auth.check.md) requesting permission for the actor to set, add, list and
remove external authorizers. An external authorizer is the authority the node asks last, after its
modules and contracts, about one action type ([auth, Authority](../README.md#authority)). No chain root answers it, so a contract that names it grants only what the [external authority](../README.md#authority) allows its issuer ([auth, Chain roots](../README.md#chain-roots)). The operations
`auth.set_authorizer`, `auth.add_authorizer`, `auth.list_authorizers` and `auth.remove_authorizer` submit it, once each,
before they read or write an assignment.

The action decides who may steer the node's authorization from outside, so it is allowed for the
node's user, the node, and the node's [manager](../../sys/README.md#manager), the manager only
for a query that originates on this node. A query over a link and a query from an MCP agent do
not pass the manager rule. A node that holds the swarm manager role is not allowed. The action
ignores `Action` and `TargetID`: a holder manages every assignment.

## Fields

* Check ([`mod.auth.check`](mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Action (string8) – The object type of the action the assignment answers for. Empty for `auth.list_authorizers`, which names none.
* TargetID (identity, optional) – The actor the assignment answers for. Nil is an assignment for every actor, and is also what an operation that names no actor submits.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Action` and
`TargetID`, not under a `Check` key. A nil `TargetID` is `null`.

## Example

```json
{
  "Type": "mod.auth.manage_authorizer_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Action": "mod.messaging.send_message_action",
    "TargetID": null
  }
}
```
