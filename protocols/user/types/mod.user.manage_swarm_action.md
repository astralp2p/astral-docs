# mod.user.manage_swarm_action

The permit of a ManageSwarm contract: the contract that gives a member node
the power to manage the node's side of the swarm. A ManageSwarm contract is a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) from the user to a
member node. It carries exactly this permit, with `Delegation` 0 and no
constraints, and expires no later than the node's Membership
([user, Management contracts](../README.md#management-contracts)). Only the
user key issues it, and no node passes the permit on. In the contract's
signable text the permit shows as the word `manage_swarm`:

```
<issuer> grants <subject> manage_swarm depth 0 until 2027-11-25 10:00:00
```

No handler is registered for this action, and no operation asks for it. The
handlers of other actions check whether the actor holds ManageSwarm, and allow
their action when it does. A node holds ManageSwarm while SwarmState holds a
ManageSwarm contract from the user to it that is in force, and the node is a
member in force and not expelled. This is the power that the `privileged` tier
gave, which no longer exists: a node that held the tier holds ManageSwarm and
[ManageUserData](mod.user.manage_user_data_action.md) now, and the two are
independent.

A node that holds ManageSwarm holds these actions as itself, and heads a
contract chain that passes them on:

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
* reading the swarm
  ([`mod.user.see_swarm_action`](mod.user.see_swarm_action.md)), and passing the
  read on through a contract it signs;
* reading objects
  ([`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md)):
  a ManageSwarm holder reads them as the `privileged` tier did, so
  [ManageUserData](mod.user.manage_user_data_action.md) adds nothing to it;
* approving app registrations and contract requests
  ([`mod.apphost.approve_app_registration_action`](../../apphost/types/mod.apphost.approve_app_registration_action.md),
  [`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md)).

It holds no
[`mod.auth.store_objects_action`](../../auth/types/mod.auth.store_objects_action.md),
though it still writes content through `vfs.write`, and no
[`mod.auth.admin_objects_action`](../../auth/types/mod.auth.admin_objects_action.md).
It does not configure the node, manage apps or serve apps, add or expel nodes,
or act or relay as the user. Only the user adds and expels nodes.

A ManageSwarm contract ends at its expiry, which is no later than its
subject's Membership, or when its subject is expelled. No entry takes back a
single management contract.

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
