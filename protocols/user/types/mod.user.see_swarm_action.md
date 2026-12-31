# mod.user.see_swarm_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission
for the actor to read what the swarm is: the active contract's metadata, the
sibling nodes and their link state, the bans the user has issued, and the
entries of SwarmState. No chain root answers it, so a contract that names it grants nothing ([auth, Chain roots](../../auth/README.md#chain-roots)).

One action gates every read op in the `user` protocol except `user.contract`,
[`user.mnemonic`](../ops/user.mnemonic.md) and
[`user.derive_identity`](../ops/user.derive_identity.md) — `user.info`,
`user.list_siblings`, `user.swarm_status`, `user.list_expelled`,
[`user.swarm_requests`](../ops/user.swarm_requests.md),
[`user.follow_swarm_state`](../ops/user.follow_swarm_state.md),
[`user.read_swarm_state_entry`](../ops/user.read_swarm_state_entry.md), a read of the
files of SwarmState ([user, SwarmState files](../README.md#swarmstate-files)) —
and `apphost.hosts`. Between them they answer one question: who belongs to this
swarm and what its state holds. [`user.contract`](../ops/user.contract.md) asks
for no action: it answers the active contract to every caller that holds a
direct link to the node. [`user.info`](../ops/user.info.md) also answers an app that a member of the
swarm hosts, which does not hold this action.

The user module's one authorizer backs it with
[`mod.user.swarm_member_role`](mod.user.swarm_member_role.md), and only on a node with an
active contract. It passes the user, this node and every member of the swarm, and so every
trusted member and manager. It ignores `EntryID`, so a member and the user see every entry.
A hosted identity gets only the entries that concern it: those whose `FiledBy` or `Subject`
is the identity, an answer that names such a request, or a
[`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) whose `Issuer` or
`Subject` is the identity ([apphost, App requests](../../apphost/README.md#app-requests)).

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* EntryID (object_id, optional) – The SwarmState entry the actor asks to see. Nil asks for the whole swarm; set asks for that one entry. It is the ID of the stored signed entry, as [`user.follow_swarm_state`](../ops/user.follow_swarm_state.md) streams it in a [`mod.user.swarm_state_ref`](mod.user.swarm_state_ref.md).

In JSON the embedded check's fields appear directly in the `Object` value, not
under a `Check` key. A nil `EntryID` is `null`.

## Example

```json
{
  "Type": "mod.user.see_swarm_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "EntryID": null
  }
}
```
