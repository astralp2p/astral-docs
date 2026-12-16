# mod.user.member_action

The permit of a Membership, the contract that makes a node part of the swarm. A
Membership is a [`mod.auth.contract`](../../auth/types/mod.auth.contract.md)
from the user, or from a manager node, to the member that carries this permit, and may carry the node's power
permits beside it ([user, Memberships](../README.md#memberships)). A contract
that carries this permit is a Membership. In the
contract's signable text the permit shows as the word `member`.

The permit gives no power beyond membership: connectivity with the swarm's
nodes as itself
([`mod.nodes.connect_action`](../../nodes/types/mod.nodes.connect_action.md)),
and reading and syncing SwarmState as itself
([`mod.user.see_swarm_action`](mod.user.see_swarm_action.md)). It reads no
objects. The powers beyond it are permits of the same contract,
[ManageSwarm](mod.user.manage_swarm_action.md) and
[ManageUserData](mod.user.manage_user_data_action.md).

A permit carrying constraints is refused. This action evaluates no constraint.

No operation asks for this action. No request for permits may ask for it
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

This action carries no extra fields of its own beyond the embedded
`mod.auth.action`. In JSON the embedded action's fields appear directly in the
`Object` value, not under an `Action` key.

## Example

```json
{
  "Type": "mod.user.member_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6"
  }
}
```
