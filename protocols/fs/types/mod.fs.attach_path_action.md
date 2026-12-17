# mod.fs.attach_path_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to expose a host path as a repository or a watch. It is a derived action, not a [grantable action](../../auth/README.md#kinds-of-type): it never appears in a clause, no contract carries it, and an app never requests it. [`fs.new_repo`](../ops/fs.new_repo.md) and [`fs.new_watch`](../ops/fs.new_watch.md) submit it, once, after they refuse a query from the network.

The action is allowed for the node's user and the node. No role backs it. Any other identity is refused unless an external authority allows it. A sibling node does not pass it.

Attaching a directory makes every file under it an addressable object, so the action reaches further than the repository it names.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* Repo (string8) – The name the operation gives the repository.
* Path (string16) – The host path the operation attaches, as sent.

In JSON the embedded check's fields appear directly in the `Object` value, beside `Repo` and `Path`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.fs.attach_path_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Repo": "photos",
    "Path": "/home/user/photos"
  }
}
```
