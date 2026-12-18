# indexing.unregister_indexer

Unregister the indexer identified by `nonce`. The node deletes the indexer's registration and its per-repository progress cursors. Stored objects are unchanged. A later `indexing.register_indexer` with the same name starts a new registration with a new nonce and no progress.

## Authorization

Own registration: asks nothing. Another identity's registration: asks [`mod.indexing.manage_indexing_action`](../types/mod.indexing.manage_indexing_action.md)`{}` before it deletes the registration. If no row passes, it returns `error_message` `index not found`, the same as for an unknown nonce. A query from the network is answered `origin not allowed: network` before the registration is looked up.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| indexing | `actor == Node` |

## Arguments

* nonce (nonce64, required) – Nonce of the indexer to unregister.

## Returned objects

The operation returns one of:
* An `error_message` object `index not found` if the nonce does not identify a known indexer, or the caller neither owns the registration nor holds `mod.indexing.manage_indexing_action`.
* An `error_message` object if unregistration fails.
* An `ack` object on success.

## Examples

```shellsession
$ astral-query indexing.unregister_indexer -nonce 0102030405060708 -out json
{"Type":"ack","Object":{}}
```
