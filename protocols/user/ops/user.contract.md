# user.contract

Return the node's active contract to a caller that holds a direct link to the
node. The operation is a read for external clients, such as a tool that shows
which user a node belongs to ([user](../README.md)). The `user` module of a
node reads no peer's contract with it: a node enters a swarm through
[`user.join`](user.join.md), and SwarmState carries every membership.

The node refuses the query in these cases, in this order:

* The caller holds no direct link to this node: answered with an
  `error_message` reading `not permitted`.
* The node has no active contract: answered with `no active contract`.

## Disclosure

The contract names the node's user. Its clauses show whether the node is a
[swarm manager](../types/mod.user.swarm_manager_role.md) or a [swarm trusted member](../types/mod.user.swarm_trusted_member_role.md) ([user, Memberships](../README.md#memberships)). Its expiry, by default 365 days after
the contract was made, shows when the user claimed the node or the node joined the swarm. Every
node that links to this node reads the contract, also a node outside the
user's swarm. In mode `1` (Visible) every node on the local
network learns this node's identity from its
[`mod.nearby.public_profile`](../../nearby/types/mod.nearby.public_profile.md)
and can link to it. In mode `2` (Stealth) a node needs the node identity or
the user identity to recognise this node on the local network.

## Authorization

Asks no action: the direct link is the guard. A caller that holds no direct link to this node is answered `not permitted` before the node reads its active contract. A session that calls with a user token calls as the user, which holds no link to the node, and is answered `not permitted`.

## Arguments

* out (string, optional) – Output encoding format. Defaults to the channel default.

## Returned objects

The query is answered with the `error_message` named in the cases above.
Otherwise the operation returns:
* A `mod.auth.signed_contract` holding the node's active contract.

## Examples

A session with the node's token calls as the node
([Session Identity, The node's token](../../../topics/session-identity.md#the-nodes-token)).
On a node linked to `03b1...`, it reads that node's contract:

```shellsession
$ export ASTRALD_APPHOST_TOKEN=<node token>
$ astral-query 03b1...:user.contract -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```
