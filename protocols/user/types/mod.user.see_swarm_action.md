# mod.user.see_swarm_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to read what the swarm is: the active contract's metadata, the
sibling nodes and their link state, the bans the user has issued, and the
names of the entries of SwarmState. When evaluating the request the auth module
matches a permit to the action by object type.

One action gates every read op in the `user` protocol except `user.contract`,
[`user.mnemonic`](../ops/user.mnemonic.md) and
[`user.derive_identity`](../ops/user.derive_identity.md) — `user.info`,
`user.list_siblings`, `user.swarm_status`, `user.list_expelled`,
[`user.swarm_requests`](../ops/user.swarm_requests.md) and
[`user.follow_swarm_state`](../ops/user.follow_swarm_state.md) — and
`apphost.hosts`. Between them they answer one question: who belongs to this
swarm and what its state holds.
[`user.exchange_membership`](../ops/user.exchange_membership.md) asks for it
after it adds the caller's Membership, before it answers this node's. A member
reads the entries of SwarmState themselves as files of this node's VFS, through
[`mod.vfs.read_action`](../../vfs/types/mod.vfs.read_action.md)
([user, Synchronisation](../README.md#synchronisation)).
[`user.contract`](../ops/user.contract.md) asks for no action: it answers the
active contract to every caller that holds a direct link to the node.

Three handlers decide it, and only on a node with an active contract. One allows
the user identity, this node and every node of the swarm that holds
[ManageSwarm](mod.user.manage_swarm_action.md), and is not node-local, so a
contract the user or a holder signs may pass the permit on. The other allows
every current member of the swarm, by its Membership alone, acting as itself.
It is node-local, so a member passes the permit on to nobody. The third allows
this node's appointed [manager](../../sys/README.md#manager), by appointment. It is node-local too, so the manager passes the permit
on to nobody.

A permit carrying constraints is refused. This action evaluates no constraint,
so honouring a narrowed permit would grant it in full.

This action replaces `mod.user.info_action`.

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

This action carries no extra fields of its own beyond the embedded
`mod.auth.action`. In JSON the embedded action's fields appear directly in the
`Object` value, not under an `Action` key.

## Example

```json
{
  "Type": "mod.user.see_swarm_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
