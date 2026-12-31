# mod.auth.clause

One line of a contract: a role or an action, and optionally a bundle of constraints
that narrow the grant.

A clause is carried by a [`mod.auth.contract`](mod.auth.contract.md), which is signed and
portable, or asked for in a
[`mod.user.contract_request`](../../user/types/mod.user.contract_request.md).
No node records a node-local grant.

A clause names one of two things, and nothing else:

* a role, at `Delegation` 0, with no constraints. The one exception is
  [`mod.apphost.app_group_member_role`](../../apphost/types/mod.apphost.app_group_member_role.md), whose
  clause always carries one, the ID of an app group;
* an action of any registered type, such as `mod.vfs.read_action`, `mod.objects.read_object_action`
  or an [action of an app](../README.md#actions-of-an-app)
  ([auth, Kinds of type](../README.md#kinds-of-type)).

A contract with any other clause is refused when it is validated and when it is indexed. A contract
with a clause or a constraint of a type the node does not know is indexed, and grants nothing until
the type is registered. A clause for an action grants only when the walk reaches a
[chain root](../README.md#chain-roots) or an issuer that the
[external authority](../README.md#external-authority) allows.

## Fields

* Type (string8) – Object type of the role or the action this clause grants
  (e.g. `mod.user.swarm_member_role`, `mod.vfs.read_action`).
* Constraints (bundle) – Optional bundle of constraint objects. When the named action
  evaluates constraints, it reads this bundle to decide whether the clause applies. A role
  that evaluates none, and an action compiled into the node that evaluates none, refuse a clause that carries a bundle.
  The external authority judges the bundle of an action of an app
  ([auth, Constraints](../README.md#constraints)). A constraint of a type the node does not know has
  no JSON form.
* Delegation (uint8) – Bounds how many further hops a delegated authority
  chain may have below a link carrying this clause; `0` is non-delegable. A role clause
  has `0`. In a chain, each link's clause must allow the number of hops below it, and
  constraints are evaluated at each link, so authority can only narrow.

## Example

```json
{
  "Type": "mod.auth.clause",
  "Object": {
    "Type": "mod.user.swarm_member_role",
    "Constraints": null,
    "Delegation": 0
  }
}
```
