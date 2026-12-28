# apphost.delete_token

Delete an access token so it no longer authenticates.

After the deletion, [`apphost.register`](apphost.register.md) issues no further token to the identity of the deleted token: a call that presents the `nonce` of the app's registration request is answered `registration declined`. The other tokens of the identity stay valid, its open sessions stay open, and [`apphost.create_token`](apphost.create_token.md) still creates a token for it.

## Authorization

Asks [`mod.apphost.manage_token_action`](../types/mod.apphost.manage_token_action.md)`{}` before it looks the token up. If no row passes, it returns `error_message` `not permitted`. Local-only — a query from the network is answered `origin not allowed: network`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| apphost | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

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
