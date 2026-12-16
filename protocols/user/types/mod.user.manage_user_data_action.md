# mod.user.manage_user_data_action

The permit of ManageUserData: the power of a member node to read the user's
objects. A [`mod.auth.contract`](../../auth/types/mod.auth.contract.md) from the
user to a member node carries it beside the member permit, in the node's
Membership, or in a separate contract the user signs
([user, Powers](../README.md#powers)). The user key issues it, and so does a
node that holds [ManageSwarm](mod.user.manage_swarm_action.md), in the
Membership it issues to a node it admits. In the
contract's signable text the permit shows as the word `manage_user_data`:

```
<issuer> grants <subject> manage_user_data depth 0 until 2027-11-25 10:00:00
```

Its handler is not node-local and allows the user alone. A second clause
answers for the issuer of a contract and allows an issuer that holds ManageSwarm
([`mod.user.manage_swarm_action`](mod.user.manage_swarm_action.md)), so a
contract that a ManageSwarm holder issues passes the permit on to its subject.
A node holds ManageUserData by the rule of
[ManageSwarm](mod.user.manage_swarm_action.md): the auth walk allows the action
to it through a ManageUserData contract from the user, or from a ManageSwarm
holder, to it that is in force, and the veto does not refuse it as expelled. This is the power that the `trusted` tier
gave, which no longer exists. The `privileged` tier included it, and the
objects that a ManageSwarm holder reads are the same, so the two powers are
independent: a node holds each of them on its own.

A node that holds ManageUserData reads objects
([`mod.auth.see_objects_action`](../../auth/types/mod.auth.see_objects_action.md))
as itself, and only as itself: no contract passes the read on from it. That is
all it gives: it covers no VFS read or write, which ManageSwarm gives, no
[`mod.auth.store_objects_action`](../../auth/types/mod.auth.store_objects_action.md)
and no
[`mod.auth.admin_objects_action`](../../auth/types/mod.auth.admin_objects_action.md).

The permit ends with its contract, at the contract's expiry, or when its
subject is expelled.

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
