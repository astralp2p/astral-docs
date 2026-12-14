# sys

The `sys` protocol holds the node's lifecycle: its state and its manager. A
new node is `fresh`. A `fresh` node appoints a manager with
[`sys.register_manager`](ops/sys.register_manager.md) and becomes `unclaimed`.
A claim makes the node `claimed`
([User and Swarm, Claiming a node](../../topics/user-and-swarm.md#claiming-a-node)).
[Node Setup](../../topics/node-setup.md) narrates the lifecycle.

## Node states

A node is in one of three states.
[`user.info`](../user/ops/user.info.md) reports the state in `State`.

| State | Condition |
|-------|-----------|
| `fresh` | The node has no active contract, has never held one, and has no manager. |
| `unclaimed` | The node has no active contract, and it has a manager or has held an active contract before. |
| `claimed` | The node has an active contract. |

* The node records at `/mod/user/config/owned` that it has held an active
  contract. The record is written when a contract activates. Expiry and
  expulsion do not clear it.
* A node without the `user` module is `fresh` until a manager is appointed,
  and `unclaimed` afterwards.
* The state waits for the `user` module to start. A read whose context ends
  first reads `fresh`.
* The apphost [gate](../apphost/README.md#gate) admits each query by the node's
  state.

## Manager

The manager is the [`App`](../../core-definitions/app.md) identity
[`sys.register_manager`](ops/sys.register_manager.md) appoints. A node has at
most one manager. Only a `fresh` node appoints a manager, and the appointment
moves the node to `unclaimed`. The node stores the manager at
`/mod/sys/manager`. A node without a record at `/mod/sys/manager` reads the
record at `/mod/apphost/manager`, where earlier nodes stored it. No operation
removes the manager. A claim keeps it.

The manager:

* holds
  [`mod.auth.configure_node_state_action`](../auth/types/mod.auth.configure_node_state_action.md)
  in every node state, `claimed` included, so it may call
  [`tree.set`](../tree/ops/tree.set.md),
  [`tree.delete`](../tree/ops/tree.delete.md) and
  [`dir.set_alias`](../dir/ops/dir.set_alias.md);
* holds [`mod.vfs.manage_action`](../vfs/types/mod.vfs.manage_action.md) and
  [`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md) for every VFS of
  the node in every node state, so it lists, creates and limits every VFS, sets
  its [evaluator](../vfs/README.md#evaluator) and reads its content; it holds no
  [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) by this rule,
  and the apphost [gate](../apphost/README.md#gate) admits the `vfs` operations
  only in the states whose list names them, by default `claimed` alone;
* holds
  [`mod.auth.admin_manage_apps_action`](../auth/types/mod.auth.admin_manage_apps_action.md)
  in every node state, `claimed` included, for a query that originates on the
  node, so it issues, lists and deletes the node's access tokens, the user's
  included; a query over a link or from an MCP agent does not admit it. It
  holds the action by appointment, not by contract: no contract chain extends
  it, and no request may ask for it;
* holds
  [`mod.auth.register_signer_action`](../auth/types/mod.auth.register_signer_action.md)
  for any key while the node is `unclaimed`, so a binding of the user's key
  can sign the claim;
* may claim the node with [`user.bootstrap`](../user/ops/user.bootstrap.md) or
  [`user.join`](../user/ops/user.join.md) under its App token;
* holds the approve action of every kind of request in SwarmState, for a query
  that originates on the node: a query over a link or from an MCP agent does
  not admit it. These are
  [`mod.user.approve_join_action`](../user/types/mod.user.approve_join_action.md),
  [`mod.user.approve_expel_action`](../user/types/mod.user.approve_expel_action.md),
  [`mod.user.approve_contract_request_action`](../user/types/mod.user.approve_contract_request_action.md),
  [`mod.apphost.approve_app_registration_action`](../apphost/types/mod.apphost.approve_app_registration_action.md)
  and
  [`mod.apphost.approve_custom_request_action`](../apphost/types/mod.apphost.approve_custom_request_action.md).
  It holds them by appointment, not by contract: no contract chain extends
  them, and no request may ask for them. With them it answers requests with
  [`user.answer_request`](../user/ops/user.answer_request.md), signed with the
  node key or the user key, never with its own key, and it may choose the user
  key. It gets no power that the node and the user lack
  ([`user.answer_request`, The manager](../user/ops/user.answer_request.md#the-manager));
* holds [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md)
  on a `claimed` node, so it reads the swarm and lists its requests with
  [`user.swarm_requests`](../user/ops/user.swarm_requests.md);
* may bring a node into the swarm with
  [`user.adopt`](../user/ops/user.adopt.md) on a `claimed` node
  ([`mod.user.adopt_node_action`](../user/types/mod.user.adopt_node_action.md)).

[`user.info`](../user/ops/user.info.md) reports the manager in `Manager`.

## Operations

* [`sys.register_manager`](ops/sys.register_manager.md) – provision a fresh App identity and appoint it the node's manager

## Types

* [`mod.sys.register_manager_request`](types/mod.sys.register_manager_request.md) – the registration an app sends to become the manager
* [`mod.sys.policy_binding`](types/mod.sys.policy_binding.md) – the wire form of one policy binding, which the node refuses
