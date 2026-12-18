# objects.remove_repository

Remove a repository by name. Built-in repositories cannot be removed.

Removing a repository saved by [`fs.new_repo`](../../fs/ops/fs.new_repo.md) or [`fs.new_watch`](../../fs/ops/fs.new_watch.md) also deletes its tree entry, so the repository is not registered again at the next node start.

## Authorization

Asks [`mod.objects.manage_repository_action`](../types/mod.objects.manage_repository_action.md)`{Repo}` before it looks up the repository. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| objects | `actor == Node` |

## Arguments

* name (string8, required) – Name of the repository to remove.
* in (string8) – Input format.
* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object if the repository is not found or cannot be removed.
* An `ack` object once the repository is removed.

## Examples

```shellsession
$ astral-query objects.remove_repository -name scratch -out json
{"Type":"ack","Object":null}
```
