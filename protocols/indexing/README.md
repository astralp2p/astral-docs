# indexing

The `indexing` protocol delivers repository change events to registered indexers. An indexer registers with `indexing.register_indexer` to receive a `nonce64` handle, then calls `indexing.subscribe` to receive a stream of `indexing.index` and `indexing.unindex` messages, acknowledging each with an `indexing.ack` before the next change is delivered.

Indexers persist their position per repository as a `Version` counter. The server tracks each indexer's confirmed state and retries unacknowledged changes with exponential back-off. `indexing.unregister_indexer` deletes an indexer's registration and its progress cursors; stored objects are unchanged.

`indexing.enable_repo` answers to
[`mod.indexing.manage_indexing_action`](types/mod.indexing.manage_indexing_action.md).
Indexing state is node-wide: enabling a repository indexes every object in it
from then on.

A registration belongs to the identity that registered it. An indexer name is
unique on the node: the owner registering the name again receives the same
nonce, and any other identity is refused. `indexing.register_indexer` and
`indexing.subscribe` require
[`mod.indexing.register_indexer_action`](types/mod.indexing.register_indexer_action.md),
which the node's user, the node and a holder of the
[hosted identity](../apphost/types/mod.apphost.hosted_identity_role.md) role pass. An app the node
hosts registers and subscribes by that role, with no contract. `indexing.register_indexer`
refuses the node as a caller, so in practice the user and the apps the node hosts register.
`indexing.subscribe` serves the owner alone. `indexing.unregister_indexer`
serves the owner, and any other caller holding
[`mod.indexing.manage_indexing_action`](types/mod.indexing.manage_indexing_action.md).
No chain root answers either action, so a contract that names one grants only what the
[external authority](../auth/README.md#external-authority) allows its issuer.
A caller that the op does not serve for a registration receives the same
answer as for an unknown nonce. All three operations reject network-originated
queries.
