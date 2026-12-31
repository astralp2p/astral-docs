# mod.auth.use_gateway_action

A [`mod.auth.check`](mod.auth.check.md) requesting permission for the actor to
use the node's public gateway service: register as a gateway-reachable node,
reserve a connection to a registered node, and forward a routed connection
through the node. No chain root answers it, so a contract that names it grants only what the [external authority](../README.md#authority) allows its issuer ([auth, Chain roots](../README.md#chain-roots)).

The action gates `gateway.node_register`, `gateway.node_connect`, and the
forwarding branch of `gateway.node_route`. Each refuses the query when the
gateway is disabled. Otherwise each submits the action with the query's caller
as the actor, and refuses the query when the action is denied. Both refusals
happen before any state changes. `gateway.node_register` and
`gateway.node_connect` answer an `error_message` reading `not permitted`.
`gateway.node_route` carries a raw stream, so it rejects the query and its
caller receives no bytes.

`gateway.node_route` addressed to the node itself is inbound-link admission, not
gateway use: it keeps its link handshake and submits no action.
`gateway.node_unregister` and `gateway.node_list` submit no action.

Every actor holds this action while the node's gateway is enabled
(`gateway.enabled` in the gateway module's config). No contract, role or swarm
membership is required. A disabled gateway refuses registration, reservation,
and forwarding even when the external authority permits the action.

Gateway use is service consumption, not network administration. Holding this
action grants nothing else.

## Fields

* Nonce (nonce64) – Random identifier for this action instance.
* ActorID (identity) – Identity of the caller performing the action.

In JSON the fields of the embedded [`mod.auth.check`](mod.auth.check.md) appear directly in
the `Object` value.

## Example

```json
{
  "Type": "mod.auth.use_gateway_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
