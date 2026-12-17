# apphost.delete_token

Delete an access token so it no longer authenticates. Local-only — a query from
the network is answered `origin not allowed: network`.

The caller must hold
[`mod.apphost.manage_token_action`](../types/mod.apphost.manage_token_action.md), which names
no identity, since it names a token. The node's user, the node and the node's [manager](../../sys/README.md#manager) hold it, the
manager only for a query that originates on this node. No app holds it. The operation answers an
`error_message` reading `not permitted` before the token is looked up when the caller is not authorized.

## Arguments

* token (string8, required) – The token to delete.

## Returned objects

The operation returns one of:
* An `error_message` object if the token is missing, unknown, or the database call failed. An unknown token returns `token not found` — a caller can distinguish an already-deleted token from a mistyped one.
* An `ack` object if the token was deleted.

## Examples

```shellsession
$ astral-query apphost.delete_token -token k7m2q5x9r3v4n8p1 -out json
{"Type":"ack","Object":null}
$ astral-query apphost.delete_token -token k7m2q5x9r3v4n8p1 -out json
{"Type":"error_message","Object":"token not found"}
```
