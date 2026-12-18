# kcp.set_endpoint_local_port

Map a remote KCP endpoint to a local UDP port. The operation answers an `error_message` reading `invalid kcp endpoint` if `endpoint` cannot be parsed; otherwise the operation fails if a mapping already exists and `replace` is false.

## Authorization

Asks [`mod.kcp.manage_endpoint_port_action`](../types/mod.kcp.manage_endpoint_port_action.md)`{}` before it parses `endpoint` or changes any mapping. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| kcp | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

## Arguments

* endpoint (string, required) – Remote KCP endpoint in `host:port` form.
* local_port (uint16, required) – Local UDP port to map the endpoint to.
* replace (bool) – When true, an existing mapping for the endpoint is replaced. Defaults to false.

## Returned objects

The operation returns one of:
* An `error_message` reading `invalid kcp endpoint` if `endpoint` cannot be parsed.
* An `error_message` object if the mapping already exists (and `replace` is false) or the mapping cannot be set.
* An `ack` object if the mapping was set successfully.

## Examples

```shellsession
$ astral-query kcp.set_endpoint_local_port -endpoint 203.0.113.10:7000 -local_port 8000 -out json
{"Type":"ack","Object":null}
```
