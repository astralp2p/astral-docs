# Contract

* A `Contract` is a grant made by one [`Identity`](identity.md) (the `Issuer`) to
  another (the `Subject`), authorising the `Subject` to represent the `Issuer` on the
  `Astral Network` in some capacity.
* A [`User`](user.md) signs a `Contract` with a [`Node`](node.md) so the `Node` can act for the
  `User`; a host `Node` issues each [`App`](app.md) it hosts a `Contract` stating that it hosts
  the `App` ([App Routing](../topics/app-routing.md#the-contract-a-host-issues)).
* A `Contract` carries an `Issuer`, a `Subject`, a list of [`Clauses`](clause.md), an
  expiry time and an optional `RequestID` of the request it answers.
* A [`Clause`](clause.md) names a [`Role`](role.md) the `Subject` holds, or an action
  the `Subject` may take. A `Clause` for an action grants only when a
  [chain root](../protocols/auth/README.md#chain-roots) or the
  [external authority](../protocols/auth/README.md#external-authority) answers it for the issuer.
* A `Contract` grants an action when one of its `Clauses` matches that action. A `Contract`
  grants a role when one of its `Clauses` names that role.
* A `Contract` carries no signatures on its own; once co-signed by both the `Issuer`
  and the `Subject` it becomes a `Signed Contract`. A `Contract` carries authority
  only when both signed it, and authority is walked from the `Subject` to the
  `Issuer`.
* See the wire type [`mod.auth.contract`](../protocols/auth/types/mod.auth.contract.md).
