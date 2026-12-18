# nodes.links

List all currently active links, ordered by creation time.

## Authorization

Asks [`mod.nodes.see_links_action`](../types/mod.nodes.see_links_action.md)`{}` before it lists any link. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nodes | `actor == Node` |
| nodes | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

## Arguments

* out (string) – Output format hint for the channel (e.g. `json`).

## Returned objects

The operation returns a stream of `mod.nodes.link_info` objects, terminated by `eos`. On a per-item send failure, an `error_message` is sent instead and the stream ends.

## Examples

```shellsession
$ astral-query nodes.links -out json
{"Type":"mod.nodes.link_info","Object":{"ID":"7c1a93b50f2e4d18","LocalIdentity":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f","RemoteIdentity":"037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590","LocalEndpoint":{"Type":"mod.tcp.endpoint","Object":"10.0.0.5:1791"},"RemoteEndpoint":{"Type":"mod.tcp.endpoint","Object":"1.2.3.4:1791"},"Outbound":true,"Network":"tcp","HighPressure":false,"BytesThroughput":1024,"Age":8040000000000,"RTT":18000000,"RTTAge":120000000000}}
{"Type":"eos","Object":null}
```
