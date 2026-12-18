# ip.local_addrs

Stream the IP addresses assigned to local network interfaces, excluding loopback addresses.

## Authorization

Asks [`mod.ip.see_addresses_action`](../types/mod.ip.see_addresses_action.md)`{}` before it reads any interface address. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| ip | `actor == Node` |
| ip | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Arguments

None.

## Returned objects

The operation returns one of:
* A `mod.ip.ip_address` object for each local interface address.
* An `error_message` object if sending an address fails.
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query ip.local_addrs -out json
{"Type":"mod.ip.ip_address","Object":"192.168.1.42"}
{"Type":"mod.ip.ip_address","Object":"10.0.0.5"}
{"Type":"eos","Object":{}}
```
