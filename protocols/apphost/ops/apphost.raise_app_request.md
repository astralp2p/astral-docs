# apphost.raise_app_request

Raise a request for the calling app: ask the swarm for a yes or no about an `intent` for a `subject`. Used by an app that this node hosts. The node builds a [`mod.apphost.app_request`](../types/mod.apphost.app_request.md) with the caller as `FiledBy`, signs it with the key it minted for the app when it registered it, adds the signed request to SwarmState and answers its entry ID. The operation takes no timeout: the request's `Timeout` is 1 hour after its `FiledAt`.

The node signs the request with the key it minted for the caller, so the caller is an app this node hosts.

A node without a user has no SwarmState and answers `this node has no user`. The default gate refuses the operation on an `unclaimed` or a `fresh` node first ([Gate](../README.md#gate)).

The node caps the open requests of one app at 64: those whose `Timeout` has not passed, answered or not. It sets no cap for the node. A request that would pass the cap is not filed and is answered `too many open app requests`. It counts open requests as [`apphost.request_contract`](apphost.request_contract.md) counts its own.

The operation answers once the request is in SwarmState and does not wait for an answer. The app learns the outcome by following SwarmState, where it sees the entries that concern it and no others ([apphost, App requests](../README.md#app-requests)).

## Authorization

Asks [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md)`{}` before it builds the request. If no row passes, it returns `error_message` `not permitted`. The operation answers a query of origin `network` with `origin not allowed: network`. A query from a web page, one that carries a web origin, is answered `origin not allowed: <origin>`: an app request records no origin, so its answerer cannot tell a page from the app. The node identity, which a local query that carries no identity runs as, is answered `not permitted`.

| Module | Who passes? |
|--------|-------------|
| apphost | `actor == Node` |
| apphost | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

## Arguments

* subject (string8, required) – The identity the request concerns, given as a hex public key or a name resolved via the directory. It may be another app.
* intent (string8, required) – What the app asks for, 1 to 64 printable ASCII bytes. Unverified.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link, or `origin not allowed: <origin>` if it carries a web origin.
* An `error_message` reading `not permitted` if the caller does not hold the hosted identity role, or is the node identity.
* An `error_message` reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` if `subject` or `intent` is missing, or `subject` does not parse. Nothing is filed.
* An `error_message` reading `invalid app request` if `intent` is empty, longer than 64 bytes or holds a byte that is not printable ASCII. Nothing is filed.
* An `error_message` reading `too many open app requests` if the caller already has 64 open requests. Nothing is filed.
* An `error_message` if the request cannot be signed or SwarmState refuses it, for example while SwarmState lacks the app's hosting contract.
* An `object_id.sha256` object, the entry ID of the request.

## Examples

```shellsession
$ astral-query apphost.raise_app_request -subject 03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6 -intent share-list -out json
{"Type":"object_id.sha256","Object":"data1..."}
```
