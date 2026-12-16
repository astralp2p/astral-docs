# mod.user.see_swarm_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to read what the swarm is: the active contract's metadata, the
sibling nodes and their link state, the bans the user has issued, and the
entries of SwarmState. When evaluating the request the auth module matches a
permit to the action by object type.

One action gates every read op in the `user` protocol except `user.contract`,
[`user.mnemonic`](../ops/user.mnemonic.md) and
[`user.derive_identity`](../ops/user.derive_identity.md) — `user.info`,
`user.list_siblings`, `user.swarm_status`, `user.list_expelled`,
[`user.swarm_requests`](../ops/user.swarm_requests.md),
[`user.follow_swarm_state`](../ops/user.follow_swarm_state.md), a read of the
files of SwarmState ([user, SwarmState files](../README.md#swarmstate-files)) —
and `apphost.hosts`. Between them they answer one question: who belongs to this
swarm and what its state holds. [`user.contract`](../ops/user.contract.md) asks
for no action: it answers the active contract to every caller that holds a
direct link to the node.

Two handlers decide it, and only on a node with an active contract. One allows
the user identity, this node and every node of the swarm that holds
[ManageSwarm](mod.user.manage_swarm_action.md),
and is not node-local, so a contract the user or a ManageSwarm holder signs may
pass the permit on. The other allows every current member of the
swarm acting as itself. It is node-local, so a member passes the
permit on to nobody.

Both handlers ignore `EntryID`, so a member and the user see every entry. A
third handler, registered by the `apphost` module, allows an app to see one
entry: an
[`mod.apphost.signed_app_request`](../../apphost/types/mod.apphost.signed_app_request.md)
whose `FiledBy` or `Subject` is the app, an answer that names such a request
and whose issuer is the swarm user or passes
[ManageSwarm](mod.user.manage_swarm_action.md) through the auth walk, which
refuses an expelled node, or a
[`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) whose
`Issuer` or `Subject` is the app ([apphost, App
requests](../../apphost/README.md#app-requests)). It allows an action whose
`EntryID` is nil to no app.

A permit carrying constraints is refused. This action evaluates no constraint,
so honouring a narrowed permit would grant it in full.

This action replaces `mod.user.info_action`.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.
* EntryID (object_id, optional) – The SwarmState entry the actor asks to see. Nil asks for the whole swarm; set asks for that one entry. It is the ID of the stored signed entry, as [`user.follow_swarm_state`](../ops/user.follow_swarm_state.md) streams it in a [`mod.user.swarm_state_ref`](mod.user.swarm_state_ref.md).

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key. A nil `EntryID` is `null`.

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
