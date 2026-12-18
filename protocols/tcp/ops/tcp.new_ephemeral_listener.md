# tcp.new_ephemeral_listener

Start an ephemeral TCP listener on the given port. The operation fails if a listener already exists on that port.

The caller must hold
[`mod.tcp.manage_listener_action`](../types/mod.tcp.manage_listener_action.md), which the
node's user and the node pass. The operation answers an `error_message` reading `not permitted` before any
socket is opened when the caller is not authorized.

## Arguments

* port (uint16, required) – TCP port to listen on.

## Returned objects

The operation returns one of:
* An `error_message` object if the port is already in use or the listener cannot be started.
* An `ack` object if the listener was started successfully.

## Examples

```shellsession
$ astral-query tcp.new_ephemeral_listener -port 9000 -out json
{"Type":"ack","Object":null}
```
