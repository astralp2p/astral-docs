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

The manager holds its powers by appointment, not by contract: no request may ask for them, except
the grantable actions below. A contract carries only two of the manager's powers: its VFS read, and
[`mod.crypto.register_signer_action`](../crypto/types/mod.crypto.register_signer_action.md), which the
manager's row also passes down a contract while the node is `unclaimed`. It is not a holder of the
[swarm manager](../user/types/mod.user.swarm_manager_role.md) role, which is a different thing:
the user grants that role to a swarm member. The node's authorizers pass it for these actions, in every node state, `claimed` included, unless a
row says otherwise. A row marked *local* passes the manager only for a query that originates on
this node; a query over a link or from an MCP agent does not pass it.

The manager:

* holds [`mod.tree.write_action`](../tree/types/mod.tree.write_action.md) and
  [`mod.dir.set_alias_action`](../dir/types/mod.dir.set_alias_action.md), so it may call
  [`tree.set`](../tree/ops/tree.set.md), [`tree.delete`](../tree/ops/tree.delete.md) and
  [`dir.set_alias`](../dir/ops/dir.set_alias.md);
* holds [`mod.vfs.manage_action`](../vfs/types/mod.vfs.manage_action.md) and
  [`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md) for every VFS of
  the node, so it lists, creates and limits every VFS, sets
  its [evaluator](../vfs/README.md#evaluator) and reads its content; it holds no
  [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) by this rule,
  and the apphost [gate](../apphost/README.md#gate) admits the `vfs` operations
  only in the states whose list names them, by default `claimed` alone. The read is
  [grantable](../auth/README.md#kinds-of-type): the manager may issue a contract that carries
  `mod.vfs.read_action` to a subject, as a swarm trusted member may, and the chain stands while
  the manager's row passes;
* holds, *local*, [`mod.apphost.manage_token_action`](../apphost/types/mod.apphost.manage_token_action.md),
  [`mod.apphost.manage_handler_action`](../apphost/types/mod.apphost.manage_handler_action.md) and
  [`mod.apphost.cancel_query_action`](../apphost/types/mod.apphost.cancel_query_action.md), so it
  issues, lists and deletes the node's access tokens, the user's included, removes the handlers
  of any session and cancels any query;
* holds, *local*, [`mod.mcp.manage_agent_action`](../mcp/types/mod.mcp.manage_agent_action.md),
  [`mod.messaging.manage_mailbox_action`](../messaging/types/mod.messaging.manage_mailbox_action.md)
  and [`mod.auth.manage_authorizer_action`](../auth/types/mod.auth.manage_authorizer_action.md);
* holds, *local*,
  [`mod.user.answer_request_action`](../user/types/mod.user.answer_request_action.md), so it may
  call [`user.answer_request`](../user/ops/user.answer_request.md), with `as` set to `node` or
  `user`. The power that decides an answer is the signer's, not the manager's;
* holds, *local*, [`mod.user.claim_node_action`](../user/types/mod.user.claim_node_action.md) and
  [`mod.user.manage_mnemonic_action`](../user/types/mod.user.manage_mnemonic_action.md), and
  holds [`mod.user.file_expel_request_action`](../user/types/mod.user.file_expel_request_action.md),
  so it may claim the node with [`user.bootstrap`](../user/ops/user.bootstrap.md) or
  [`user.join`](../user/ops/user.join.md) under its App token;
* holds [`mod.crypto.register_signer_action`](../crypto/types/mod.crypto.register_signer_action.md)
  for any key while the node is `unclaimed`, so a binding of the user's key can sign the claim.
  The row ends with the claim. A `ContractPermits` clause for the action changes nothing, since the
  node, which signs the hosting contract, holds the action itself never;
* holds, *local*, [`mod.shell.sudo_action`](../shell/types/mod.shell.sudo_action.md) for the
  node, in every node state, so a local query of the manager may act as the node. The row names
  the manager and the node, and no one else; no contract carries the action. The manager signs
  with the node's key ([`crypto.sign_hash`](../crypto/ops/crypto.sign_hash.md),
  [`crypto.sign_text`](../crypto/ops/crypto.sign_text.md)) and signs a contract as the node
  ([`auth.sign_contract`](../auth/ops/auth.sign_contract.md)). An authenticated manager session
  on [apphost IPC](../../topics/astral-ipc.md) is a local query, and it may route any query with
  the node as `Caller`. The target operation then sees the node, so the manager holds everything
  the node holds: a [shell](../shell/ops/shell.shell.md) as the node, a write on every VFS,
  the node's other rows, and queries to peers as the node with any swarm role the node holds;
* holds the [hosted identity](../apphost/types/mod.apphost.hosted_identity_role.md) role like
  every app the node hosts, through its hosting contract, so it registers handlers, advertises
  services, reads and registers blueprints, and registers describers, finders, searchers and
  indexers as itself.

The manager acts as itself and, for a local query, as the node, with all the node's authority. It
acts as no other identity,
and no clause of its contract carries
[`mod.shell.sudo_action`](../shell/types/mod.shell.sudo_action.md).

[`user.info`](../user/ops/user.info.md) reports the manager in `Manager`.

## Operations

* [`sys.register_manager`](ops/sys.register_manager.md) – provision a fresh App identity and appoint it the node's manager

## Types

* [`mod.sys.register_manager_request`](types/mod.sys.register_manager_request.md) – the registration an app sends to become the manager
* [`mod.sys.policy_binding`](types/mod.sys.policy_binding.md) – the wire form of one policy binding, which the node refuses
