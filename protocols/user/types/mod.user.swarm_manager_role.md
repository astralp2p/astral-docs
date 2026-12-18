# mod.user.swarm_manager_role

A [role](../../../core-definitions/role.md): the identity manages the swarm. It is held by the
user, and by a node the user gives it in a Membership
([user, Memberships](../README.md#memberships)). Only the user makes a manager: a swarm manager
adopts no node with this role among the `Powers`.

A swarm manager passes the actions listed under Swarm manager in
[auth, Roles](../../auth/README.md#roles): adopting nodes, approving app registrations and
contract requests, reading the node's config tree, aliases, log, agents, mailboxes, links,
sessions, holes, endpoint ports, addresses and nearby nodes, and discovering services. It does
not expel: only the user does.

The role is not a [chain root](../../auth/README.md#chain-roots): a contract that a manager issues
passes none of these actions on.

A swarm manager is also a [swarm trusted member](mod.user.swarm_trusted_member_role.md) and a
[swarm member](mod.user.swarm_member_role.md).

It is held without a contract by the user. A contract that carries it has `Delegation` 0,
no constraints, and an issuer that holds the role.

An app never requests it.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.user.swarm_manager_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": null
  }
}
```
