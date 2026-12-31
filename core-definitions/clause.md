# Clause

* A `Clause` is one line of a [`Contract`](contract.md): a role or an action it grants.
* A `Clause` names the [`Object Type`](object-type.md) of a [`Role`](role.md) or of an
  action.
* A `Clause` may carry an optional [`Bundle`](bundle.md) of constraints that narrow the
  grant. A `Role` clause carries none.
* A `Clause` carries a `Delegation`: how many further hops may pass it on. A `Role` clause
  has `Delegation` `0`.
* A `Role` or any registered action may be a `Clause`
  ([Kinds of type](../protocols/auth/README.md#kinds-of-type)). A `Clause` for an action grants
  only when the walk reaches a chain root ([Chain roots](../protocols/auth/README.md#chain-roots))
  or an issuer the [external authority](../protocols/auth/README.md#external-authority) allows.
* Every role and action that takes constraints evaluates them to decide whether the `Clause` applies.
  A type that evaluates none refuses a clause that carries a `Constraints` bundle.
* See the wire type [`mod.auth.clause`](../protocols/auth/types/mod.auth.clause.md).
