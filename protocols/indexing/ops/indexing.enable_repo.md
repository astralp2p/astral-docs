# indexing.enable_repo

Enable or disable indexing for a named object repository. Pass `disable` to deactivate a previously enabled repo. The op returns `ErrRepositoryNotFound` if the repository name is not known to the objects module.

## Authorization

Asks [`mod.indexing.manage_indexing_action`](../types/mod.indexing.manage_indexing_action.md)`{Repo}` before it looks up the repository. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| indexing | `actor == Node` |

## Arguments

* repo (string, required) – Name of the object repository to enable or disable.
* disable (bool) – When true, disables the repository instead of enabling it. Defaults to false.

## Returned objects

The operation returns one of:
* An `error_message` object if the repository is not found or the operation fails.
* An `ack` object on success.

## Examples

```shellsession
$ astral-query indexing.enable_repo -repo myrepo -out json
{"Type":"ack","Object":{}}
```

```shellsession
$ astral-query indexing.enable_repo -repo myrepo -disable true -out json
{"Type":"ack","Object":{}}
```
