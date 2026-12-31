# mod.nodes.resolve_endpoints_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
resolve the endpoints this node knows for an identity. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`nodes.resolve_endpoints`](../ops/nodes.resolve_endpoints.md) submits it, once, for its caller.

The action is allowed for a holder of the
[swarm member](../../user/types/mod.user.swarm_member_role.md) role: the node's user, the
node, and every identity that holds the role through a Membership, which a
[swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) and a
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) hold as well. An app, a node
outside the swarm and an expelled node hold nothing. The authorizer answers for the actor of
the check alone, so a member cannot hand the action on by signing a contract.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.nodes.resolve_endpoints_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
