# apphost.register_handler

Register an IPC query handler for the caller's identity. The host forwards
inbound queries targeting the caller to the given endpoint. Local-only — a query
from the network is answered `origin not allowed: network`.

The caller must hold
[`mod.apphost.register_handler_action`](../types/mod.apphost.register_handler_action.md), which
the node's user and every holder of the
[hosted identity](../types/mod.apphost.hosted_identity_role.md) role pass: an app this node
hosts passes it through its hosting contract. The operation refuses the node identity as
caller, since the router runs a local query that carries no identity as the node, and answers it
`not permitted`. It answers an `error_message` reading `not permitted` before any
handler is installed when the caller is not authorized.

The handler records the guest session that registered it, alongside the
identity it answers for. [`apphost.bind`](apphost.bind.md) matches the recorded session when it
removes handlers by token.

The host does not dial the endpoint at registration. The host dials the
endpoint for each inbound query. A failed dial removes the handler, and the
host ends the bind session that bound the handler's token for the recorded
session, as [`apphost.bind`](apphost.bind.md) describes.

The operation expects an IPC dial endpoint, so it is not usable over the
WebSocket transport; a WebSocket client registers through the
register-service flow in the
[WebSocket transport](../../../topics/ws-transport.md) topic.

## Arguments

* endpoint (string8, required) – IPC endpoint in `<proto>:<address>` form (e.g. `tcp:127.0.0.1:9001`, `unix:/tmp/app.sock`).
* token (nonce64, required) – Callback auth token presented to the handler on each dial.

## Returned objects

The operation returns one of:
* An `error_message` object if there was an error.
* An `ack` object if the handler was registered.

The operation answers `origin not allowed: network` if the query arrives from
the network, and `not permitted` if the caller is not authorized.

## Examples

```shellsession
$ astral-query apphost.register_handler -endpoint tcp:127.0.0.1:9001 -token a3f1c2d4e5b6f708 -out text
#[ack]
```
