# indexing.register_indexer

Register a new indexer with a human-readable name for the caller and return its assigned nonce. The nonce is used in subsequent `indexing.subscribe` and `indexing.unregister_indexer` calls.

The registration belongs to the caller. A name is unique on the node. When the caller already owns a registration with the name, the op returns that registration's nonce. When another identity owns it, the op returns an error and no nonce.

## Authorization

Asks [`mod.indexing.register_indexer_action`](../types/mod.indexing.register_indexer_action.md)`{}` before it registers the indexer. If no row passes, it returns `error_message` `not permitted`. A query from the network is answered `origin not allowed: network` before the action is asked. The node passes a row as a caller but is answered `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| indexing | `actor == Node` |
| apphost | `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |

## Arguments

* name (string, required) – Human-readable name for the indexer.

## Returned objects

The operation returns one of:
* An `error_message` object `indexer name registered by another identity` if another identity owns a registration with the name.
* An `error_message` object if registration fails.
* A `nonce64` object containing the assigned indexer nonce.

## Examples

```shellsession
$ astral-query indexing.register_indexer -name myindexer -out json
{"Type":"nonce64","Object":"0102030405060708"}
```
