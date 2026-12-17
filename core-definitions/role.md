# Role

* A `Role` is a state an [`Identity`](identity.md) holds, such as being a swarm manager or a
  hosted app. It is an [`Object Type`](object-type.md) that names the state and no thing it
  acts on.
* An identity holds a `Role` through a handler of the node or through a
  [`Clause`](clause.md) of a [`Contract`](contract.md).
* A `Role` clause is never delegable: its `Delegation` is `0`. No `Role` is requested by an
  [`App`](app.md).
* A `Role` backs actions. A node's authorizer for an action asks whether the actor holds the
  `Role` that backs it.
* There are five: swarm manager, swarm trusted member, swarm member, hosted identity and
  hosted mailbox. See [Roles](../protocols/auth/README.md#roles).
