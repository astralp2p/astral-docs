# mod.user.tier

A swarm member's tier, fixed when it joins. A membership contract carries the
tier as its one tier permit: a [`mod.auth.contract`](../../auth/types/mod.auth.contract.md)
from the user to the member with exactly one permit, which is not delegable and
carries no constraints.

The wire form is a `string8` holding the word itself. The text form is the word verbatim; JSON encodes the type as that same string. The empty word, and any word not listed below, is not a valid value.

## Values

| Value | Tier permit | Meaning |
|-------|-------------|---------|
| `member` | [`mod.user.member_action`](mod.user.member_action.md) | Links to the swarm, reads and syncs SwarmState, and has connectivity with the swarm's nodes as itself (`mod.nodes.connect_action`). It reads no objects. |
| `trusted` | [`mod.user.trusted_action`](mod.user.trusted_action.md) | Everything a `member` has, and reads objects as itself ([`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md)). |
| `privileged_member` | [`mod.user.privileged_member_action`](mod.user.privileged_member_action.md) | Everything a `trusted` has, and acts for the user except adding and expelling nodes: it administers the node's network ([`mod.auth.admin_network_action`](../../auth/types/mod.auth.admin_network_action.md)) and approves app registrations ([`mod.user.approve_app_registration_action`](mod.user.approve_app_registration_action.md)). |

A node that holds several active memberships has the highest tier among them.

Only the user adds nodes, at every tier. The user key signs the membership of
a joiner when it approves the join request
([`mod.user.join_request`](mod.user.join_request.md)), whatever tier the joiner
asks for, and only the user key signs an expulsion. A membership names its tier and
never changes it.

## Example

```json
{
  "Type": "mod.user.tier",
  "Object": "trusted"
}
```
