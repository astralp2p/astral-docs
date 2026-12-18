# ip.default_gateway

Return the IP address of the default network gateway.

## Authorization

Asks [`mod.ip.see_addresses_action`](../types/mod.ip.see_addresses_action.md)`{}` before it reads the gateway. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| ip | `actor == Node` |
| ip | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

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
