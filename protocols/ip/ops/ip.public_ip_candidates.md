# ip.public_ip_candidates

Stream the candidate public IP addresses for the local node, collected from all registered `PublicIPCandidateProvider` sources.

## Authorization

Asks [`mod.ip.see_addresses_action`](../types/mod.ip.see_addresses_action.md)`{}` before it collects any candidate. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| ip | `actor == Node` |
| ip | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Arguments

None.

## Returned objects

The operation returns one of:
* A `mod.ip.ip_address` object for each candidate public address.
* An `error_message` object if sending an address fails.
* An `eos` object terminating the stream.

## Examples

```shellsession
$ astral-query ip.public_ip_candidates -out json
{"Type":"mod.ip.ip_address","Object":"203.0.113.7"}
{"Type":"eos","Object":{}}
```
