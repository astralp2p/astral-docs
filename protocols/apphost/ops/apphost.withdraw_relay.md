# apphost.withdraw_relay

Take back the relay contract of an app or a mailbox on this node. The relay contract is the [`mod.nodes.relay_for_action`](../../nodes/types/mod.nodes.relay_for_action.md) contract that `identity` issues to this node when it registers ([`apphost.register`](apphost.register.md)). From the next authorization on, this node accepts no query relayed for `identity` under that contract, and attaches it to no outgoing query of `identity`. The ten-year contract that a registration issues would otherwise outlive a removed or misbehaving app.

The withdrawal holds on this node alone. A copy of the contract on a sibling stays, and so do the identity's access tokens ([`apphost.delete_token`](apphost.delete_token.md)). The contract stays in the object store, and no authorization reads it again. The withdrawal takes back every unexpired relay contract of `identity` that this node holds, including a copy of one that `identity` issued to a sibling. This node still counts each of them as arrived, so a relay for `identity` from that sibling is refused at once, with no wait ([Authorizing the relay](../../../topics/app-routing.md#authorizing-the-relay)).

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`.

The caller must hold
[`mod.auth.admin_manage_apps_action`](../../auth/types/mod.auth.admin_manage_apps_action.md).
The operation answers an `error_message` reading `not permitted` before `identity` is resolved when the caller is not authorized.

## Arguments

* identity (string8, required) – The app or the mailbox whose relay contract is taken back, given as a hex public key or a name resolved via the directory.
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `error_message` if `identity` does not resolve, such as `unknown identity`, or if the withdrawal fails.
* An `error_message` reading `relay contract not found` if `identity` issued no unexpired relay contract that this node still reads.
* An `ack` object if the node took back at least one relay contract.

## Examples

```shellsession
$ astral-query apphost.withdraw_relay -identity 03c5a1e0b7d92f4c6a8e13d05b7f29a4c6e8d1f3a5b70c92e4d6f8a1b3c5d7e9f0 -out json
{"Type":"ack","Object":null}
$ astral-query apphost.withdraw_relay -identity 03c5a1e0b7d92f4c6a8e13d05b7f29a4c6e8d1f3a5b70c92e4d6f8a1b3c5d7e9f0 -out json
{"Type":"error_message","Object":"relay contract not found"}
```
