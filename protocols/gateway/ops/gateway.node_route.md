# gateway.node_route

Route a raw connection to the named node. The node resolves `identity` before either branch runs, and rejects the query when `identity` does not resolve or resolves to the anonymous identity. When the named node is this node, the raw stream is accepted and an inbound link is established. Otherwise the connection is forwarded by recursively issuing `gateway.node_route` toward the named node, carrying the resolved identity in hex as `identity`, and piping both sides.

## Authorization

Inbound (the named node is this node): asks nothing; the link handshake authenticates the peer. Forwarding (the named node is another node): asks [`mod.auth.use_gateway_action`](../../auth/types/mod.auth.use_gateway_action.md)`{}` before it accepts the stream or routes any outbound query. If no row passes, it rejects the query, and the caller receives no bytes. While `gateway.enabled` is off, it rejects a forwarding query the same way without asking; the inbound branch does not need it.

| Module | Who passes? |
|--------|-------------|
| gateway | `Gateway.Enabled` |

## Arguments

* identity (string8, required) – Identity of the node to route the connection to, given as a hex public key or a name resolved via the directory.

## Returned objects

The operation rejects the query if `identity` does not resolve or resolves to the anonymous identity, and rejects a forwarding query if the gateway is disabled or the caller is not authorized. Otherwise it accepts the raw query and transfers bytes bidirectionally. No typed objects are written to the response; the response stream is the routed connection payload.
