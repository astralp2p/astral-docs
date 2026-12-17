# Clause

* A `Clause` is one line of a [`Contract`](contract.md): a role or an action it grants.
* A `Clause` names the [`Object Type`](object-type.md) of a [`Role`](role.md) or of an
  action.
* A `Clause` may carry an optional [`Bundle`](bundle.md) of constraints that narrow the
  grant. A `Role` clause carries none.
* A `Clause` carries a `Delegation`: how many further hops may pass it on. A `Role` clause
  has `Delegation` `0`.
* Only a `Role` and a grantable action may be a `Clause`. Every other action is never in a
  `Contract` ([Kinds of type](../protocols/auth/README.md#kinds-of-type)).
* When the named action supports constraints, it evaluates them to decide whether the
  `Clause` applies; an action that does not is allowed unconditionally.
* See the wire type [`mod.auth.clause`](../protocols/auth/types/mod.auth.clause.md).
