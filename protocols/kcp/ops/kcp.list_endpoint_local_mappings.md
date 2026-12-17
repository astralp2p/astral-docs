# kcp.list_endpoint_local_mappings

Stream all current remote-endpoint-to-local-port mappings. The operation emits one `mod.kcp.endpoint_local_mapping` object per mapping, then terminates with `eos`.

The caller must hold
[`mod.kcp.see_endpoint_ports_action`](../types/mod.kcp.see_endpoint_ports_action.md), which the
node's user, the node and a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role pass. The operation answers an `error_message` reading `not permitted` before any
mapping is read when the caller is not authorized.

## Arguments

No arguments.

## Returned objects

The operation returns one of:
* A `mod.kcp.endpoint_local_mapping` object for each stored mapping.
* An `error_message` object if sending a mapping fails.
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query kcp.list_endpoint_local_mappings -out json
{"Type":"mod.kcp.endpoint_local_mapping","Object":{"Address":"203.0.113.10:7000","Port":8000}}
{"Type":"eos","Object":null}
```
