# kcp.new_ephemeral_listener

Start an ephemeral KCP listener on the given UDP port. The operation fails if a listener already exists on that port.

A listener that accepts no connection within the idle timeout closes itself and frees the port. The default idle timeout is 15 minutes, and `ephemeral_idle_timeout` in the module configuration sets it. A zero timeout disables the behaviour. A listener that has accepted at least one connection never closes itself, because closing it closes the UDP socket its accepted sessions use.

The caller must hold
[`mod.kcp.manage_endpoint_port_action`](../types/mod.kcp.manage_endpoint_port_action.md), which
a holder of the [swarm member](../../user/types/mod.user.swarm_member_role.md) role passes.
The operation answers an `error_message` reading `not permitted` before any
socket is opened when the caller is not authorized.

## Arguments

* port (uint16, required) – UDP port to listen on.

## Returned objects

The operation returns one of:
* An `error_message` object if the port is already in use or the listener cannot be started.
* An `ack` object if the listener was started successfully.

## Examples

```shellsession
$ astral-query kcp.new_ephemeral_listener -port 9000 -out json
{"Type":"ack","Object":null}
```
