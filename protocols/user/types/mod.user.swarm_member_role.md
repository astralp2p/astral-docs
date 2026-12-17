# mod.user.swarm_member_role

A [role](../../../core-definitions/role.md): the identity belongs to the swarm. A Membership, the
contract that makes a node part of the swarm, carries this role as its clause
([user, Memberships](../README.md#memberships)). It is a
[`mod.auth.contract`](../../auth/types/mod.auth.contract.md) from the user, or from a manager
node, to the member.

The role backs connectivity and shared state: [`mod.user.see_swarm_action`](mod.user.see_swarm_action.md),
[`mod.nodes.resolve_endpoints_action`](../../nodes/types/mod.nodes.resolve_endpoints_action.md), [`mod.nodes.migrate_session_action`](../../nodes/types/mod.nodes.migrate_session_action.md),
[`mod.nat.traverse_action`](../../nat/types/mod.nat.traverse_action.md) and [`mod.kcp.manage_endpoint_port_action`](../../kcp/types/mod.kcp.manage_endpoint_port_action.md). It reads no objects and
changes nothing on the node.

It is held without a contract by the user, the node, a
[swarm trusted member](mod.user.swarm_trusted_member_role.md) and so a
[swarm manager](mod.user.swarm_manager_role.md). A contract that carries it has `Delegation` 0,
no constraints, and an issuer that holds the role.

An expelled node holds nothing. An app never requests it.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.user.swarm_member_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": null
  }
}
```
