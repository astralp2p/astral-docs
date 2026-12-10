# mod.user.tier

A swarm member's tier, fixed when it joins. A membership contract carries the
tier as its one tier permit: a [`mod.auth.contract`](../../auth/types/mod.auth.contract.md)
from the user to the member with exactly one permit, which is not delegable and
carries no constraints.

The wire form is a `string8` holding the word itself. The text form is the word verbatim; JSON encodes the type as that same string. The empty word, and any word not listed below, is not a valid value.

## Values

| Value | Tier permit | Meaning |
|-------|-------------|---------|
| `member` | [`mod.user.member_action`](mod.user.member_action.md) | Links to the swarm, reads and syncs SwarmState, and has connectivity with the swarm's nodes as itself ([`mod.nodes.connect_action`](../../nodes/types/mod.nodes.connect_action.md)). It reads no objects. |
| `trusted` | [`mod.user.trusted_action`](mod.user.trusted_action.md) | Everything a `member` has, and reads objects as itself ([`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md)). |
| `privileged_member` | [`mod.user.privileged_member_action`](mod.user.privileged_member_action.md) | Everything a `trusted` has, and the power of a Privileged node ([below](#privileged_member)). |

A node that holds several active memberships has the highest tier among them.

Only the user adds nodes, at every tier. The user key signs the membership of
a joiner when it approves the join request
([`mod.user.join_request`](mod.user.join_request.md)), whatever tier the joiner
asks for, and only the user key signs an expulsion. A membership names its tier and
never changes it.

### privileged_member

A `privileged_member` node holds these actions as itself, and heads a contract
chain that passes them on:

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
* approving app registrations and contract requests
  ([`mod.user.approve_app_registration_action`](mod.user.approve_app_registration_action.md),
  [`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md)).

It holds no
[`mod.auth.store_objects_action`](../../auth/types/mod.auth.store_objects_action.md),
though it still writes content through `vfs.write`, and no
[`mod.auth.admin_objects_action`](../../auth/types/mod.auth.admin_objects_action.md).
It does not configure the node, manage apps or serve apps, add or expel nodes,
or act or relay as the user.

## Example

```json
{
  "Type": "mod.user.tier",
  "Object": "trusted"
}
```
