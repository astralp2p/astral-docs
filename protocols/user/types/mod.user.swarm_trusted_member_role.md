# mod.user.swarm_trusted_member_role

A [role](../../../core-definitions/role.md): the swarm member is trusted with reads of the node's
objects. It backs [`mod.objects.read_object_action`](../../objects/types/mod.objects.read_object_action.md), [`mod.objects.search_object_action`](../../objects/types/mod.objects.search_object_action.md) and
[`mod.vfs.read_action`](../../vfs/types/mod.vfs.read_action.md) on any VFS, and nothing that changes state.

It is a [chain root](../../auth/README.md#chain-roots): it answers for the issuer of a contract that
carries one of these three actions. The [swarm manager role](mod.user.swarm_manager_role.md) is not.

It is held without a contract by the user and by a [swarm manager](mod.user.swarm_manager_role.md).
A node holds it through a Membership clause the user signs
([user, Memberships](../README.md#memberships)). A contract that carries it has `Delegation` 0,
no constraints, and an issuer that holds the role.

A swarm trusted member is also a [swarm member](mod.user.swarm_member_role.md).

Because the role is a chain root, the user, a trusted member or a manager may pass object
reads and VFS reads down a contract, and an approver that holds the role approves an app's request for
them. The chain ends when the issuer loses the role. A holder also approves an app's request for an
[action of an app](../../auth/README.md#actions-of-an-app)
([`mod.user.approve_contract_request_action`](mod.user.approve_contract_request_action.md)). An app never requests the role itself.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.user.swarm_trusted_member_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": null
  }
}
```
