# nodes.add_endpoint

Register a network endpoint for a given identity. The endpoint is stored with a default TTL of 90 days.
A pull of the identity's endpoints never moves the expiry of this row earlier,
whether or not the answer lists the endpoint
([Withdrawn endpoints](../README.md#withdrawn-endpoints)).

## Authorization

Asks [`mod.nodes.manage_endpoints_action`](../types/mod.nodes.manage_endpoints_action.md)`{}` before it resolves `identity` or stores the endpoint. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nodes | `actor == Node` |

## Arguments

* identity (string8, required) – The identity of the node the endpoint belongs to, given as a hex public key or a name resolved via the directory.
* endpoint (string, required) – The endpoint to add, formatted as `<network>:<address>` (e.g. `tcp:1.2.3.4:1791`).
* in (string) – Input format hint for the channel (e.g. `json`).
* out (string) – Output format hint for the channel (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` object if `identity` does not resolve.
* An `error_message` object reading `missing identity` if `identity` resolves to the anonymous identity.
* An `error_message` object if the endpoint cannot be parsed or stored.
* An `ack` object if the endpoint was registered successfully.

## Examples

```shellsession
$ astral-query nodes.add_endpoint -identity 02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f -endpoint tcp:1.2.3.4:1791 -out json
{"Type":"ack","Object":null}
```
