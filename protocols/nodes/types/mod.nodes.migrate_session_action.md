# mod.nodes.migrate_session_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
answer a session migration that its peer started. It is a derived action, not a [grantable action](../../auth/README.md#kinds-of-type): no contract carries it, and a clause that names it is refused when a contract is validated and when it is indexed. An app never requests it.

[`nodes.migrate_session`](../ops/nodes.migrate_session.md) submits it, once, for its caller when it runs without `start`.

The action is allowed for a holder of the
[swarm member](../../user/types/mod.user.swarm_member_role.md) role: the node's user, the
node, and every identity that holds the role through a Membership, which a
[swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) and a
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) hold as well. An app, a node
outside the swarm and an expelled node hold nothing. The authorizer answers for the actor of
the check alone, so a member cannot hand the action on by signing a contract.

The action admits every member, and the operation lets in only the node across the session's link, as [`nodes.migrate_session`](../ops/nodes.migrate_session.md) states.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.nodes.migrate_session_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
