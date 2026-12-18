# nodes.new_link

Establish a new link to the named node, either by dialing a specific endpoint or by running the configured link strategies until one succeeds.

## Authorization

Asks [`mod.nodes.manage_links_action`](../types/mod.nodes.manage_links_action.md)`{}` before it resolves `identity` or schedules a link task. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nodes | `actor == Node` |

## Arguments

* identity (string8, required) – The identity of the node to link to, given as a hex public key or a name resolved via the directory.
* endpoint (string) – If set, dial this specific endpoint, formatted as `<network>:<address>`. Otherwise the operation runs link strategies.
* strategies (string) – Comma-separated list of link strategy names to try (e.g. `basic,tor,nat`). If empty, all registered strategies are used. Ignored when `endpoint` is set.
* out (string) – Output format hint for the channel (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `unknown identity` if `identity` does not resolve.
* An `error_message` reading `invalid endpoint` if `endpoint` is not `network:address` or does not parse, and `unsupported network` if no parser serves its network.
* An `error_message` if the link task cannot be scheduled.
* An `error_message` object if linking fails, including when endpoint resolution fails.
* A `mod.nodes.link_info` object describing the newly created link.

## Examples

```shellsession
$ astral-query nodes.new_link -identity 037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590 -strategies basic -out json
{"Type":"mod.nodes.link_info","Object":{"ID":"7c1a93b50f2e4d18","LocalIdentity":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f","RemoteIdentity":"037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590","LocalEndpoint":{"Type":"mod.tcp.endpoint","Object":"10.0.0.5:1791"},"RemoteEndpoint":{"Type":"mod.tcp.endpoint","Object":"1.2.3.4:1791"},"Outbound":true,"Network":"tcp","HighPressure":false,"BytesThroughput":0,"Age":2000000,"RTT":null,"RTTAge":null}}
```

```shellsession
$ astral-query nodes.new_link -identity 037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590 -endpoint tcp:1.2.3.4:1791 -out json
{"Type":"mod.nodes.link_info","Object":{"ID":"3e7d2c1b9a40f582","LocalIdentity":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f","RemoteIdentity":"037f990e61acee8a7697966afd29dd88f3b1f8a7b14d625c4f8742bd952003a590","LocalEndpoint":{"Type":"mod.tcp.endpoint","Object":"10.0.0.5:1791"},"RemoteEndpoint":{"Type":"mod.tcp.endpoint","Object":"1.2.3.4:1791"},"Outbound":true,"Network":"tcp","HighPressure":false,"BytesThroughput":0,"Age":2000000,"RTT":null,"RTTAge":null}}
```
