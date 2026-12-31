# mod.vfs.owner_role

A [role](../../../core-definitions/role.md): the identity has one or more VFSes on this node, or may
[create its own](../README.md#creation). It backs
[`mod.vfs.read_action`](mod.vfs.read_action.md) and [`mod.vfs.write_action`](mod.vfs.write_action.md)
for the identity's own VFSes, and nothing else. The role belongs to the identity, not to one VFS:
an identity owns every VFS it holds, whatever its name, and the role carries no name.

The role is a [chain root](../../auth/README.md#chain-roots): it answers for the issuer of a contract
that carries one of these two actions. A VFS owner may therefore lend a read or a write of its own
VFSes by a contract it signs itself ([`auth.sign_contract`](../../auth/ops/auth.sign_contract.md)).
A clause that lists the owner's identity lends every VFS of the owner, and a clause that lists a
[`mod.vfs.ref`](mod.vfs.ref.md) lends only the VFS of that name.
The role answers only when the issuer is the identity of the VFS the action names, its `VFSID`, so a
contract from an owner grants nothing on another identity's VFS. No approval of an app's request passes through the role:
the approver asks the action without a VFS, so the role never answers it. The user alone
approves a request for a write, through its own row for [`mod.vfs.write_action`](mod.vfs.write_action.md).
The user or a swarm manager approves a request for a read.

It is held by an identity that has at least one VFS on this node, by a holder of
[`mod.apphost.hosted_identity_role`](../../apphost/types/mod.apphost.hosted_identity_role.md), which creates its
VFSes by using them, and by the node for its own VFSes. The node passes it to the direct caller only, so a contract that
carries it grants nothing: a clause for the role is accepted and has no effect. A clause for the role has `Delegation` 0 and no
constraints. An app never requests it.

## Fields

* Nonce (nonce64) – Random identifier for this question.
* ActorID (identity) – Identity the question is about.
* AuthorizesFor (object, optional) – The action the role is asked for; `null` when asked for itself.

In JSON the fields of the embedded [`mod.auth.role_check`](../../auth/types/mod.auth.role_check.md)
appear directly in the `Object` value.

## Example

```json
{
  "Type": "mod.vfs.owner_role",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "AuthorizesFor": null
  }
}
```
