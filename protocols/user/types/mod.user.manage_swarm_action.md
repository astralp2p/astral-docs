# mod.user.manage_swarm_action

The permit of a ManageSwarm contract: the management contract that gives a
member node the power to manage the swarm. A ManageSwarm contract is a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) from the user, or
from a node that holds ManageSwarm, to a member node. It carries exactly this
permit, with `Delegation` 0 and no constraints
([user, Management contracts](../README.md#management-contracts)). In the
contract's signable text the permit shows as the word `manage_swarm`:

```
<issuer> grants <subject> manage_swarm depth 0 until 2027-11-25 10:00:00
```

No handler is registered for this action, and no operation asks for it. The
handlers of other actions check whether the actor holds ManageSwarm, and allow
their action when it does. A node holds ManageSwarm while SwarmState holds a
ManageSwarm contract to it that is in force, the node is a member and not
expelled, and the contract's issuer is the user or a node that holds
ManageSwarm in turn, at most three node-issued links from the user.

A node that holds ManageSwarm holds these actions as itself, unless an item
says otherwise, and heads a contract chain that passes them on:

* administering the node's network
  ([`mod.auth.admin_network_action`](../../auth/types/mod.auth.admin_network_action.md));
* reading node state
  ([`mod.auth.see_node_state_action`](../../auth/types/mod.auth.see_node_state_action.md));
* reading and changing every VFS
  ([`mod.vfs.read_action`](../../vfs/types/mod.vfs.read_action.md),
  [`mod.vfs.write_action`](../../vfs/types/mod.vfs.write_action.md));
* discovering services
  ([`mod.services.service_discovery_action`](../../services/types/mod.services.service_discovery_action.md)):
  every service on every other node as itself, and on its own node only through
  a contract it signs;
* using blueprints
  ([`mod.auth.use_blueprints_action`](../../auth/types/mod.auth.use_blueprints_action.md));
* reading the swarm through a contract it signs
  ([`mod.user.see_swarm_action`](mod.user.see_swarm_action.md)); every member
  reads it as itself;
* approving app registrations and contract requests
  ([`mod.apphost.approve_app_registration_action`](../../apphost/types/mod.apphost.approve_app_registration_action.md),
  [`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md)),
  and heading the chain of the contract it issues to answer one;
* the approve actions of join and expel requests
  ([`mod.user.approve_join_action`](mod.user.approve_join_action.md),
  [`mod.user.approve_expel_action`](mod.user.approve_expel_action.md)), and
  introducing and expelling nodes
  ([`mod.user.admin_swarm_action`](mod.user.admin_swarm_action.md)), on every
  node but its own: a node does not hold these actions as itself through its
  own ManageSwarm. The Membership that answers a join request carries the user
  key's signature, and only the user, a node's manager and a caller that may
  sign as the user choose that key
  ([`user.answer_request`, Signers](../ops/user.answer_request.md#signers)), so
  a holder does not answer a join request as itself. An expulsion carries the
  user key's signature too (a ManageSwarm holder's expel: pending operator
  decision).

It also does these, which no contract passes on:

* answering app requests of level `manage_swarm` as itself, with its node key
  ([`mod.apphost.approve_custom_request_action`](../../apphost/types/mod.apphost.approve_custom_request_action.md)),
  under a node-local handler;
* bringing nodes in with its node key: when the holder itself or its manager
  calls [`user.adopt`](../ops/user.adopt.md) on the holder
  ([`mod.user.adopt_node_action`](mod.user.adopt_node_action.md)), the holder
  issues the new node's Membership and signs it with its node key, expiring no
  later than its own Membership and ManageSwarm contract
  ([user, Joins](../README.md#joins));
* issuing a management contract, ManageSwarm or
  [ManageUserData](mod.user.manage_user_data_action.md), to a member node,
  which SwarmState admits
  ([user, Management contracts](../README.md#management-contracts)). No
  operation issues one yet: today only the claim issues management contracts,
  with the user key (granting one after a join: pending operator decision).

It holds no
[`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md),
which ManageUserData gives, no
[`mod.auth.store_objects_action`](../../auth/types/mod.auth.store_objects_action.md),
though it still writes content through `vfs.write`, and no
[`mod.auth.admin_objects_action`](../../auth/types/mod.auth.admin_objects_action.md).
It does not configure the node, manage apps or serve apps, or act or relay as
the user.

A ManageSwarm contract ends at its expiry, which is no later than its
subject's Membership, or when SwarmState holds an expulsion of its subject or
of a node in its chain. Every management contract and every Membership a node
issued is void once that node no longer holds ManageSwarm. No entry takes back
a single management contract.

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
  "Type": "mod.user.manage_swarm_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
