# mod.auth.use_blueprints_action

A [`mod.auth.action`](mod.auth.action.md) requesting permission for the actor to
read and register the node's [blueprints](../../../topics/blueprints.md).

One action covers every blueprint operation — `objects.blueprints`,
`objects.get_blueprint` and `objects.register_blueprint`. Each submits the
action with the query's caller as the actor and answers `not permitted` when
the action is denied, before it reads or registers a blueprint.

The action reads no object and writes no object.
[`mod.auth.see_objects_action`](mod.auth.see_objects_action.md) and
[`mod.auth.store_objects_action`](mod.auth.store_objects_action.md) do not cover
the blueprint operations.

A registered blueprint is node-wide: every caller decodes the type through it
from then on.

A permit for this action carries no constraints. A permit whose `Constraints`
bundle is non-empty is refused rather than granted in full.

The user identity, the node's own identity and every node of the swarm that
holds [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md), also at
the head of a contract chain, hold this action by default. A node of the swarm
without ManageSwarm does not hold it under its own identity.
A local caller carrying no identity is routed as the node's own identity.

An app this node hosts holds the action as itself: the `apphost` module's
hosting handler admits the subject of an active
[`mod.apphost.hosted_app_action`](../../apphost/types/mod.apphost.hosted_app_action.md)
contract whose issuer is this node, which every
[`apphost.register`](../../apphost/ops/apphost.register.md) issues to its new
app and [`sys.register_manager`](../../sys/ops/sys.register_manager.md) issues
to the manager. A registered app syncs the blueprints of its types, so hosting
it means serving them. The handler answers for the hosted app alone: no
contract chain extends it.

Any other identity, a node member included, holds the action through a signed
contract.

## Fields

* Action ([`mod.auth.action`](mod.auth.action.md)) – The embedded base action carrying the Nonce and ActorID.

In JSON the embedded action's fields appear directly in the `Object` value, not
under an `Action` key.

## Example

```json
{
  "Type": "mod.auth.use_blueprints_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
