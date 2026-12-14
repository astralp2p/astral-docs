# mod.user.member_action

The permit of a Membership, the one contract that makes a node part of the
swarm. A Membership is a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) from the user, or
from a node that holds [ManageSwarm](mod.user.manage_swarm_action.md), to the
member that carries exactly this permit, with `Delegation` 0 and no
constraints ([user, Memberships](../README.md#memberships)). A contract that
carries this permit beside any other permit, or with a `Delegation` above 0 or
constraints, is no Membership, and SwarmState rejects it. In the contract's
signable text the permit shows as the word `member`.

A Membership gives no power beyond membership. The management contracts,
[ManageSwarm](mod.user.manage_swarm_action.md) and
[ManageUserData](mod.user.manage_user_data_action.md), give a member more, each
as a contract of its own.

A permit carrying constraints is refused. This action evaluates no constraint.

No operation asks for this action yet. No request for permits may ask for it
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
