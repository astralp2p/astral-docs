# mod.objects.search_object_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to learn where objects are. A contract may carry it, and an app may request it, because the swarm trusted member role is a [chain root](../../auth/README.md#chain-roots) for it. [`objects.contains`](../ops/objects.contains.md), [`objects.describe`](../ops/objects.describe.md), [`objects.find`](../ops/objects.find.md), [`objects.search`](../ops/objects.search.md) and [`objects.scan`](../ops/objects.scan.md) submit it, once.

The action is allowed for the node's user, the node, and a holder of the
[swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) role, which a
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) also holds. A VFS identity is
allowed for an object any of its VFSes holds, for itself as the direct caller: it cannot lend the right by a
contract. Any other identity holds it through a signed contract that carries it, issued by an
identity that holds it through the swarm trusted member role, such as the user, or that the
[external authority](../../auth/README.md#external-authority) allows it. The node's, the
user's own and a VFS identity's rows answer for the direct caller alone.

A clause for this action carries no constraints. A clause with a non-empty `Constraints` bundle is
refused rather than granted in full.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* ObjectID (object_id) – The object the operation names; nil when it names none.
* Repo (string8) – The repository the operation names; empty when it names none.

In JSON the embedded check's fields appear directly in the `Object` value, beside `ObjectID` and
`Repo`, not under a `Check` key.

## Example

```json
{
  "Type": "mod.objects.search_object_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "ObjectID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp",
    "Repo": "local"
  }
}
```
