# Contract

* A `Contract` is a permission granted by one [`Identity`](identity.md) (the `Issuer`) to
  another (the `Subject`), authorising the `Subject` to represent the `Issuer` on the
  `Astral Network` in some capacity.
* A [`User`](user.md) signs a `Contract` with a [`Node`](node.md) so the `Node` can act for the
  `User`.
* A host `Node` issues each [`App`](app.md) it hosts a `Contract`: the `Node` is the
  `Issuer`, the `App` the `Subject`, and its one
  [`Permit`](../protocols/apphost/types/mod.apphost.hosted_app_action.md) says that the `Node`
  hosts the `App`. That `Contract` is the `Node`'s attestation, not a delegation: it lets other
  `Nodes` find the `App`'s host and admit its traffic, and it never lets the `App` act as the
  `Node`. Its authority is walked from the `App` to the `Node`, where it ends
  ([App Routing](../topics/app-routing.md#the-contract-a-host-issues)).
* A `Contract` carries an `Issuer`, a `Subject`, a list of [`Permits`](permit.md), and an
  expiry time.
* A `Contract` grants an action when one of its `Permits` matches that action.
* A `Contract` carries no signatures on its own; once co-signed by both the `Issuer`
  and the `Subject` it becomes a `Signed Contract`. A `Contract` carries authority
  only when both signed it, and authority is walked from the `Subject` to the
  `Issuer`.
* See the wire type [`mod.auth.contract`](../protocols/auth/types/mod.auth.contract.md).
