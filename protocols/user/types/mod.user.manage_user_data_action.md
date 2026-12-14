# mod.user.manage_user_data_action

The permit of a ManageUserData contract: the management contract that gives a
member node the power to read the user's objects. A ManageUserData contract
is a [`mod.auth.contract`](../../auth/types/mod.auth.contract.md) from the
user, or from a node that holds
[ManageSwarm](mod.user.manage_swarm_action.md), to a member node. It carries
exactly this permit, with `Delegation` 0 and no constraints
([user, Management contracts](../README.md#management-contracts)). In the
contract's signable text the permit shows as the word `manage_user_data`:

```
<issuer> grants <subject> manage_user_data depth 0 until 2027-11-25 10:00:00
```

No handler is registered for this action, and no operation asks for it. A node
holds ManageUserData by the rule of ManageSwarm: SwarmState holds a
ManageUserData contract to it that is in force, the node is a member and not
expelled, and the contract's issuer is the user or a node that holds
ManageSwarm, at most three node-issued links from the user.

A node that holds ManageUserData reads objects
([`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md))
as itself, and heads a contract chain that passes the read on. That is all it
gives: it covers no VFS read or write, which ManageSwarm gives, no
[`mod.auth.store_objects_action`](../../auth/types/mod.auth.store_objects_action.md)
and no
[`mod.auth.admin_objects_action`](../../auth/types/mod.auth.admin_objects_action.md).
A node that holds ManageUserData alone issues no management contract.

A ManageUserData contract ends at its expiry, which is no later than its
subject's Membership, or when SwarmState holds an expulsion of its subject or
of a node in its chain. It is void once its issuer, a node, no longer holds
ManageSwarm. No entry takes back a single management contract.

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
  "Type": "mod.user.manage_user_data_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
