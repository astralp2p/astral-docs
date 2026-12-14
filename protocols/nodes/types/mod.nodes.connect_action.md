# mod.nodes.connect_action

A [`mod.auth.action`](../../auth/types/mod.auth.action.md) requesting permission
for the actor to keep connectivity with the node: to resolve its endpoints,
punch a hole to it and consume the hole, reflect a punch socket off it, set up
its `kcp` listener and port mapping, and move a session onto a link with it.
It covers no network administration, which stays
[`mod.auth.admin_network_action`](../../auth/types/mod.auth.admin_network_action.md).

Nine operations submit the action with the query's caller as the actor:
[`nodes.resolve_endpoints`](../ops/nodes.resolve_endpoints.md),
[`nat.node_punch`](../../nat/ops/nat.node_punch.md),
[`nat.reflect_udp`](../../nat/ops/nat.reflect_udp.md),
[`kcp.new_ephemeral_listener`](../../kcp/ops/kcp.new_ephemeral_listener.md),
[`kcp.close_ephemeral_listener`](../../kcp/ops/kcp.close_ephemeral_listener.md),
[`kcp.set_endpoint_local_port`](../../kcp/ops/kcp.set_endpoint_local_port.md)
and
[`kcp.remove_endpoint_local_port`](../../kcp/ops/kcp.remove_endpoint_local_port.md)
on every call, and
[`nodes.migrate_session`](../ops/nodes.migrate_session.md) and
[`nat.node_consume_hole`](../../nat/ops/nat.node_consume_hole.md) when they
answer the node across the link or the hole. When the node starts either of
these two itself, they submit `mod.auth.admin_network_action` instead.

## Holders

Three handlers decide it
([auth, Authority in a swarm](../../auth/README.md#authority-in-a-swarm)):

* One allows the user identity and the node's own identity, also before the
  claim, when no swarm exists yet. It is not node-local, so a contract the user
  or the node signs delegates the action through the walk.
* One allows every current member of the node's swarm, by its Membership
  alone, acting as itself. It is node-local, so a member passes the action on to nobody.
* One allows every caller that holds `mod.auth.admin_network_action`, through
  its handler, a contract chain or an external authority. It is node-local: it
  answers for the caller and never for the issuer of a contract.

A network link does not make a node a member, and neither does an app
registration.

A permit for this action carries no constraints. A permit whose `Constraints`
bundle is non-empty is refused rather than granted in full. No contract request
may ask for this action
([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)).

## Fields

* Action ([`mod.auth.action`](../../auth/types/mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

The action carries no field beyond the embedded base action. In JSON the
embedded action's fields appear directly in the `Object` value, not under an
`Action` key.

## Example

```json
{
  "Type": "mod.nodes.connect_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
