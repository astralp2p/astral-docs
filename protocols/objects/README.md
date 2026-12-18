# objects

The `objects` protocol provides access to typed astral objects across repositories: storing, reading, describing, searching, finding providers, and managing the repositories themselves.

* [Object Discovery](../../topics/object-discovery.md) - how `objects.search`, `objects.describe`, and `objects.find` fan out across registered providers
* [External Providers](../../topics/external-providers.md) - how an app registers as a searcher, describer, or finder and serves the discovery calls routed back to it

## Authorization

Every op in this protocol except [`objects.echo`](ops/objects.echo.md), [`objects.new`](ops/objects.new.md) and [`objects.push`](ops/objects.push.md) asks one action before it acts. [Auth, Actions](../auth/README.md#objects-indexing-fs-vfs) lists who passes each.

| Ops | Action | Kind |
|-----|--------|------|
| [`objects.read`](ops/objects.read.md), [`objects.load`](ops/objects.load.md), [`objects.probe`](ops/objects.probe.md) | [`mod.objects.read_object_action`](types/mod.objects.read_object_action.md) | grantable |
| [`objects.contains`](ops/objects.contains.md), [`objects.describe`](ops/objects.describe.md), [`objects.find`](ops/objects.find.md), [`objects.search`](ops/objects.search.md), [`objects.scan`](ops/objects.scan.md) | [`mod.objects.search_object_action`](types/mod.objects.search_object_action.md) | grantable |
| [`objects.repositories`](ops/objects.repositories.md) | [`mod.objects.list_repositories_action`](types/mod.objects.list_repositories_action.md) | not grantable |
| [`objects.create`](ops/objects.create.md), [`objects.store`](ops/objects.store.md) | [`mod.objects.store_object_action`](types/mod.objects.store_object_action.md) | not grantable |
| [`objects.delete`](ops/objects.delete.md), [`objects.purge`](ops/objects.purge.md) | [`mod.objects.delete_object_action`](types/mod.objects.delete_object_action.md) | not grantable |
| [`objects.new_mem`](ops/objects.new_mem.md), [`objects.remove_repository`](ops/objects.remove_repository.md) | [`mod.objects.manage_repository_action`](types/mod.objects.manage_repository_action.md) | not grantable |
| [`objects.blueprints`](ops/objects.blueprints.md), [`objects.get_blueprint`](ops/objects.get_blueprint.md) | [`mod.objects.read_blueprint_action`](types/mod.objects.read_blueprint_action.md) | not grantable |
| [`objects.register_blueprint`](ops/objects.register_blueprint.md) | [`mod.objects.register_blueprint_action`](types/mod.objects.register_blueprint_action.md) | not grantable |
| [`objects.register_describer`](ops/objects.register_describer.md) | [`mod.objects.register_describer_action`](types/mod.objects.register_describer_action.md) | not grantable |
| [`objects.register_finder`](ops/objects.register_finder.md) | [`mod.objects.register_finder_action`](types/mod.objects.register_finder_action.md) | not grantable |
| [`objects.register_searcher`](ops/objects.register_searcher.md) | [`mod.objects.register_searcher_action`](types/mod.objects.register_searcher_action.md) | not grantable |

A [grantable action](../auth/README.md#kinds-of-type) may appear in a contract clause and an app may request it. The reads and the searches are the only grantable actions of this protocol, and neither takes constraints. A clause that names any other action of this protocol is refused when a contract is validated, and [`apphost.request_contract`](../apphost/ops/apphost.request_contract.md) refuses a request that carries one. The node's user and the node pass those actions, and for the blueprint ops and the three register ops a holder of the [hosted identity](../apphost/types/mod.apphost.hosted_identity_role.md) role passes them too. An app does not store objects: `objects.create` and `objects.store` refuse it, and it keeps its files in its own [VFS](../vfs/README.md).

[`objects.echo`](ops/objects.echo.md), [`objects.new`](ops/objects.new.md) and [`objects.push`](ops/objects.push.md) ask nothing: they touch no repository, or, for `objects.push`, each receiver decides.

Storing and deleting are separate actions. An identity that passes the first may
add to a repository and not empty it.

The node asks the registration action of a provider each time it routes a call to it: [`mod.objects.register_describer_action`](types/mod.objects.register_describer_action.md), [`mod.objects.register_finder_action`](types/mod.objects.register_finder_action.md) or [`mod.objects.register_searcher_action`](types/mod.objects.register_searcher_action.md), for the provider as the actor. A provider that no longer passes is removed.
