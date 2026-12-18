# kcp.close_ephemeral_listener

Stop an ephemeral KCP listener running on the given UDP port. The operation fails if no ephemeral listener exists on that port.

The caller must hold
[`mod.kcp.manage_endpoint_port_action`](../types/mod.kcp.manage_endpoint_port_action.md), which
a holder of the [swarm member](../../user/types/mod.user.swarm_member_role.md) role passes.
The operation answers an `error_message` reading `not permitted` before any
listener is closed when the caller is not authorized.

## Arguments

* port (uint16, required) – UDP port of the listener to close.

## Returned objects

The operation returns one of:
* An `error_message` object if the listener does not exist or cannot be closed.
* An `ack` object if the listener was stopped successfully.

## Examples

```shellsession
$ astral-query kcp.close_ephemeral_listener -port 9000 -out json
{"Type":"ack","Object":null}
```
