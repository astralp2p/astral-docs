# ip.default_gateway

Return the IP address of the default network gateway.

The caller must hold
[`mod.ip.see_addresses_action`](../types/mod.ip.see_addresses_action.md), which the node's
user, the node and a holder of the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role pass. The operation answers an `error_message` reading `not permitted` before the
gateway is read when the caller is not authorized.

## Arguments

None.

## Returned objects

The operation returns one of:
* An `error_message` object if the default gateway cannot be determined.
* A `mod.ip.ip_address` object containing the gateway address.

## Examples

```shellsession
$ astral-query ip.default_gateway -out json
{"Type":"mod.ip.ip_address","Object":"192.168.1.1"}
```
