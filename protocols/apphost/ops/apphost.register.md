# apphost.register

Register an app on this node: file a registration request in SwarmState, wait until an approver that auth allows approves it, and answer an access token of the new app identity. Used by apps and agents to bootstrap themselves on first run.

After accepting the query, the operation reads one
[`mod.apphost.register_request`](../types/mod.apphost.register_request.md) from
the channel. The request carries the name the app gives itself, `Name`, its optional `Icon`, and two optional asks, `Vfs` and `Evaluator`. The request asks for no clauses: the app holds only the hosting contract this node issues it, which carries the [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md) role and nothing else, and asks for actions with [`apphost.request_contract`](apphost.request_contract.md).

The operation files a `mod.apphost.signed_register_identity_request` that this node signs. The request names this node as `FiledBy` and holds `Name`, `Icon`, the web origin of the caller (empty for a local IPC caller), the asks, and a `Timeout` 1 hour after the time of filing. The node verifies none of `Name`, `Icon` and the origin: they are display fields for the approver.

When the app sends an `Icon`, the operation stores its bytes as one object, after the caps below pass, and the request names the ObjectID. The object stays on this node, which holds it against purge for 1 hour, the time the request is open, and for the app, with no end, once it mints the app. A call that re-attaches to a request stores nothing. A node that no user has claimed files no request and drops the icon.

An approval decides the registration. While `register_auto_approve` is on in the `apphost` module's configuration, this node approves its own request automatically, with no [`user.answer_request`](../../user/ops/user.answer_request.md); the setting is off by default. A decline that this node or the swarm user issued stops that automatic approval. No node approves the registration of another host on its own, whatever role it holds, the swarm manager role included. Otherwise the registration waits for an approval with `user.answer_request`: by the user, `as=user` on a node that can sign with the user key, or by a holder of the swarm manager role, `as=node`. With the setting off, this node waits for that answer also when it holds the swarm manager role itself, as a node a claim made does. A decline does not end the wait: the request's `Timeout` does, and the operation then answers `registration declined`.

Once an approval stands, this node mints the app: it generates the keypair of the new identity, signs the hosting contract from this node to the app, which names the request as `RequestID`, and stores the key and the contract. The contract is the result of the request. The operation then issues an access token of the new identity, valid for 10 years, and answers it.

On a node that no user has claimed, the operation files no request. SwarmState admits no entry there. The node mints the app at once when auth allows this node to approve a registration that names no request. The contract of an app minted before the claim stays out of SwarmState, also once the node is claimed, so the siblings never learn that app. A claimed node adds the contract of every app it mints to SwarmState.

The optional `nonce` argument binds the call to its request. A nonce is at least 128 random bits, such as 32 hex digits. The request holds the SHA-256 of the nonce, never the nonce, and every member of the swarm reads the request, so a short nonce could be guessed from the hash offline. The node therefore refuses a nonce shorter than 26 characters with `nonce shorter than 26 characters`, before it reads the registration or files anything. A later call that presents the same nonce, while the request's `Timeout` has not passed, re-attaches to the request: it waits for the same result, and it receives an access token of the same app, also after the app was minted. A call without a nonce, or with another one, never re-attaches: it files a request of its own.

The astral-go and astral-py clients draw a nonce of their own and send it on every call. Once a token arrives, they draw a new nonce, so the next call registers another app. A call that ends without a token keeps the nonce, so a retry re-attaches.

The node caps the open registration requests it filed. A request is open until its `Timeout` passes or SwarmState holds its result. A call that would file a request is declined when the node holds 4 open requests of the caller's web origin and the same `Name`, or 64 open requests in all.

The default gate admits `apphost.register`, with a token or without, on an
`unclaimed` and on a `claimed` node, and refuses it on a `fresh` node
([Gate](../README.md#gate)). A `fresh` node appoints a manager first with
[`sys.register_manager`](../../sys/ops/sys.register_manager.md).

After the access token is minted, the operation creates the `default`
[`VFS`](../../vfs/README.md) of the new identity. The VFS counts toward the limits
of the identity, which follow the `byte_limit`, `inode_limit` and `vfs_limit` keys of
the `vfs` module configuration until [`vfs.set_quota`](../../vfs/ops/vfs.set_quota.md)
sets them ([vfs, Limits](../../vfs/README.md#limits)). The request holds the asks, and the operation reads them from the request, not from the call. The operation then names the app the
[evaluator](../../vfs/README.md#evaluator) of its own identity, with the endpoint
`astral://<app identity>:vfs.authorize`, so the node asks the app about a read
or a write of any VFS of the app that the built-in rules refuse. The evaluator
belongs to the identity, so it also answers for the VFSes the app is given later
under other names. Two fields of the request turn this off, and both are on when absent:

* `Vfs` false creates no VFS, and `Evaluator` then has no effect.
* `Evaluator` false creates the VFS and leaves the evaluator of the app empty.

Creating the VFS and naming the evaluator ask no action. A
failure to create the VFS or to name the evaluator answers an `error_message`
and no token, though the identity, its contract and its token exist by then. An app registered with
the defaults serves `vfs.authorize`; an app that does not registers with
`Evaluator` false.
[`sys.register_manager`](../../sys/ops/sys.register_manager.md) provisions the
manager app without a request and without a VFS.

## Authorization

Asks [`mod.apphost.approve_app_registration_action`](../types/mod.apphost.approve_app_registration_action.md)`{RequestID}` for the issuer of each approval of the filed request, not for the caller, before it mints the app. An approval whose issuer passes no row is not acted on: the registration waits until the request's `Timeout`, and the operation then returns `error_message` `registration declined`. On a node that no user has claimed, asks [`mod.apphost.approve_app_registration_action`](../types/mod.apphost.approve_app_registration_action.md)`{}` for this node instead, before it mints the app with no request. If no row passes, it returns `error_message` `registration declined: this node is unclaimed and register_auto_approve is off`. Local-only — a query from the network is answered `origin not allowed: network`.

| Module | Who passes? |
|--------|-------------|
| apphost | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |
| apphost | `actor == Node && SelfApproves(RequestID)` |

## Arguments

* in (string8) – Input format.
* out (string8) – Output format.
* nonce (string) – Binds the call to its registration request, as described above. At least 128 random bits; a nonce shorter than 26 characters is refused. Without it, the call never re-attaches.

The registration travels as the channel's single input object, with the name and the asks in it,
not in arguments. A query that names an argument other than `in`, `out` and `nonce`, `name`
among them, is answered `unknown argument: <name>`, and no request is filed.

A channel that closes before the input object arrives receives no answer, and
no request is filed. `astral-query` keeps the channel open after stdin ends
([Ending input](../../../tools/astral-query.md#ending-input)).

## Returned objects

The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query
  arrived over a link.
* An `error_message` object reading `nonce shorter than 26 characters` if
  `nonce` is not empty and shorter than 26 characters. No request is filed.
* An `error_message` object reading `icon larger than 65535 bytes` if `Icon` is
  larger. No request is filed.
* An `error_message` object reading `unknown argument: <name>` if the query
  names an argument other than `in`, `out` and `nonce`.
* An `error_message` object reading `unexpected object: <type>` if the input
  object is not a `mod.apphost.register_request`, for example
  `unexpected object: eos` for an `eos`.
* An `error_message` object reading `registration declined: this node is unclaimed and register_auto_approve is off` if no user has claimed the node and auth does not allow the node to approve the registration.
* An `error_message` object reading `registration declined: 4 requests of this name and origin are open` or `registration declined: 64 registration requests of this node are open` if a cap refuses the call.
* An `error_message` object reading `registration declined` if the request's `Timeout` passes with no result.
* An `error_message` object if any later step failed.
* An `apphost.access_token` object containing the new app's token.

## Examples

```shellsession
$ echo '{"Type":"mod.apphost.register_request","Object":{"Name":"notes","Vfs":true,"Evaluator":true}}' | astral-query apphost.register -in json -out json
{"Type":"apphost.access_token","Object":{"Identity":"03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f","Token":"b9c2e1a3d4f5867a","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
```

Registering with a nonce, so that a repeated call after a dropped connection receives a token of the same app:

```shellsession
$ echo '{"Type":"mod.apphost.register_request","Object":{"Name":"notes","Vfs":true,"Evaluator":true}}' | astral-query apphost.register -nonce 7d3f9c1e5a2b40868e1f0c3b9a6d2e47 -in json -out json
{"Type":"apphost.access_token","Object":{"Identity":"03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f","Token":"b9c2e1a3d4f5867a","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
```

Registering without the evaluator, so the new VFS asks no one:

```shellsession
$ echo '{"Type":"mod.apphost.register_request","Object":{"Name":"notes","Vfs":true,"Evaluator":false}}' | astral-query apphost.register -in json -out json
{"Type":"apphost.access_token","Object":{"Identity":"03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f","Token":"b9c2e1a3d4f5867a","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
```
