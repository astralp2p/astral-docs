# kcp.remove_endpoint_local_port

Remove the local UDP port mapping for a remote KCP endpoint. The operation answers an `error_message` reading `invalid kcp endpoint` if `endpoint` cannot be parsed.

The caller must hold
[`mod.kcp.manage_endpoint_port_action`](../types/mod.kcp.manage_endpoint_port_action.md), which
a holder of the [swarm member](../../user/types/mod.user.swarm_member_role.md) role passes.
The operation answers an `error_message` reading `not permitted` before
`endpoint` is parsed or any mapping changes when the caller is not authorized.

## Arguments

* endpoint (string8, required) – Remote KCP endpoint in `host:port` form.

## Returned objects

The operation returns one of:
* An `error_message` reading `invalid kcp endpoint` if `endpoint` cannot be parsed.
* An `error_message` object if the mapping does not exist or cannot be removed.
* An `ack` object if the mapping was removed successfully.

## Examples

```shellsession
$ astral-query kcp.remove_endpoint_local_port -endpoint 203.0.113.10:7000 -out json
{"Type":"ack","Object":null}
```
