# apphost.withdraw_hosted_app

Take back the hosted_app contract of an app or a mailbox on this node. The hosted_app contract is the [`mod.apphost.hosted_app_action`](../types/mod.apphost.hosted_app_action.md) contract that a host issues to `identity` when it mints it: an app at its registration ([`apphost.register`](apphost.register.md)), or a mailbox or an MCP agent when it is created. From the next authorization on, this node reads the contract no more: it accepts no query relayed for `identity` under that contract, and takes no host of `identity` from it. The ten-year contract that a registration issues would otherwise outlive a removed or misbehaving app.

The withdrawal holds on this node alone. A copy of the contract on a sibling stays, and so do the identity's access tokens ([`apphost.delete_token`](apphost.delete_token.md)). The contract stays in the object store, and no authorization reads it again. The withdrawal takes back every unexpired hosted_app contract whose subject is `identity` that this node holds, including a copy of one that a sibling issued to `identity`, and no contract of another app. This node still counts each of them as arrived, so a relay for `identity` from that sibling is refused at once, with no wait ([Authorizing the relay](../../../topics/app-routing.md#authorizing-the-relay)).

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`.

The caller must hold
[`mod.auth.admin_manage_apps_action`](../../auth/types/mod.auth.admin_manage_apps_action.md).
The operation answers an `error_message` reading `not permitted` before `identity` is resolved when the caller is not authorized.

The operation was named `apphost.withdraw_relay` before the hosted_app contract replaced the app's relay contract. Its argument and its answers are unchanged, except that `relay contract not found` now reads `hosted_app contract not found`.

## Arguments

* identity (string8, required) – The app or the mailbox whose hosted_app contract is taken back, given as a hex public key or a name resolved via the directory.
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `error_message` if `identity` does not resolve, such as `unknown identity`, or if the withdrawal fails.
* An `error_message` reading `hosted_app contract not found` if this node holds no unexpired hosted_app contract whose subject is `identity` that it still reads.
* An `ack` object if the node took back at least one hosted_app contract.

## Examples

```shellsession
$ astral-query apphost.withdraw_hosted_app -identity 03c5a1e0b7d92f4c6a8e13d05b7f29a4c6e8d1f3a5b70c92e4d6f8a1b3c5d7e9f0 -out json
{"Type":"ack","Object":null}
$ astral-query apphost.withdraw_hosted_app -identity 03c5a1e0b7d92f4c6a8e13d05b7f29a4c6e8d1f3a5b70c92e4d6f8a1b3c5d7e9f0 -out json
{"Type":"error_message","Object":"hosted_app contract not found"}
```
