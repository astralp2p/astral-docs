# sys

The `sys` protocol holds the node's lifecycle: its state and its manager. A
new node is `fresh`. A `fresh` node appoints a manager with
[`sys.register_manager`](ops/sys.register_manager.md) and becomes `unclaimed`.
A claim makes the node `claimed`
([User and Swarm, Claiming a node](../../topics/user-and-swarm.md#claiming-a-node)).
[Node Setup](../../topics/node-setup.md) narrates the lifecycle.

The protocol also describes the device the node runs on, through the native
service `sys` and two operations ([Device](#device)).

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

The manager holds its powers by appointment, not by contract: no contract passes them on, since
the manager's rows answer for the direct caller alone, and no
[chain root](../auth/README.md#chain-roots) answers for it. It is not a holder of the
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
  the node, so it lists and creates every VFS, sets the limits and
  the [evaluator](../vfs/README.md#evaluator) of any identity and reads every VFS; it holds no
  [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) by this rule,
  and the apphost [gate](../apphost/README.md#gate) admits the `vfs` operations
  only in the states whose list names them, by default `claimed` alone. The read is the
  manager's own: a contract that the manager issues for `mod.vfs.read_action` grants nothing, as
  the manager's row answers for the direct caller alone;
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
  `user`. The power that decides an answer is the signer's, not the manager's: with `as=user`,
  on a node that signs with the user key, it approves a request for
  [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) on any VFS;
* holds, *local*, [`mod.user.claim_node_action`](../user/types/mod.user.claim_node_action.md) and
  [`mod.user.manage_mnemonic_action`](../user/types/mod.user.manage_mnemonic_action.md), and
  holds [`mod.user.file_expel_request_action`](../user/types/mod.user.file_expel_request_action.md),
  so it may claim the node with [`user.bootstrap`](../user/ops/user.bootstrap.md) or
  [`user.join`](../user/ops/user.join.md) under its App token;
* holds [`mod.crypto.register_signer_action`](../crypto/types/mod.crypto.register_signer_action.md)
  for any key while the node is `unclaimed`, so a binding of the user's key can sign the claim.
  The row ends with the claim. A `ContractPermits` clause for the action changes nothing, since the
  node, which signs the hosting contract, holds the action itself never, and no contract passes
  the manager's row on;
* holds, *local*, [`mod.shell.sudo_action`](../shell/types/mod.shell.sudo_action.md) for the
  node, in every node state, so a local query of the manager may act as the node. The row names
  the manager and the node, and no one else; no contract grants the action. The manager signs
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

## Device

A node offers a native [service](../../topics/services.md) named `sys`. Its
[offering](../services/types/services.update.md) describes the device the node
runs on. `ProviderID` is the node identity. The offering lists no operations.

`Info` holds one attachment per fact, in this order:

| Attachment | Fact | Present |
|------------|------|---------|
| [`mod.sys.device_class`](types/mod.sys.device_class.md) | the class of device the astrald build is made for | always |
| [`mod.sys.device_os`](types/mod.sys.device_os.md) | the operating system family | always |
| [`mod.sys.device_arch`](types/mod.sys.device_arch.md) | the CPU architecture | always |
| [`mod.sys.os_version`](types/mod.sys.os_version.md) | the operating system release | when the node can read it |
| [`mod.sys.hardware`](types/mod.sys.hardware.md) | the CPU count and the total memory | always |
| [`mod.sys.power_source`](types/mod.sys.power_source.md) | where the device draws power | always |
| [`mod.sys.battery`](types/mod.sys.battery.md) | the charge and the state of the battery | exactly when the device has a battery |
| [`mod.sys.astrald_version`](types/mod.sys.astrald_version.md) | the astrald build the node runs | always |

* A missing attachment means the fact is not reported. A missing
  `mod.sys.battery` means the device has no battery.
* A reader takes a `Class`, `Source` or `State` value it does not know as
  `unknown`.
* A distribution sets `Class` when it builds astrald. A build that sets none
  reports `unknown`. `Class` does not change while the node runs.
* The offering follows the [visibility](../services/ops/services.discover.md#visibility)
  rules of a native service. An entry for `sys` in the
  [private list](../services/types/mod.services.private_list.md) hides the whole
  offering. No entry hides a single attachment.
* An app can advertise a service named `sys` too. A consumer keeps only the
  offerings whose `ProviderID` is a node of its swarm.

A follow of `sys` receives an update when a fact changes:

* A change of `Source`, of the battery `State`, or of the presence of a battery
  sends an update at once.
* A change of the battery `Level` alone sends at most one update per 60 s, with
  the latest level.
* An offering that did not change sends no update.

[`sys.battery`](ops/sys.battery.md) and [`sys.device`](ops/sys.device.md)
answer the same facts to a caller on the device itself:

* They answer the facts of the present offering, so an operation and the
  offering never differ.
* They answer once. A caller that needs each change follows the service.
* They answer on a node without the `services` module too.
* The private list does not apply to them.
* A query from the network is refused. A caller on another device reads the
  service.

## Operations

* [`sys.register_manager`](ops/sys.register_manager.md) – provision a fresh App identity and appoint it the node's manager
* [`sys.battery`](ops/sys.battery.md) – return the battery of the device
* [`sys.device`](ops/sys.device.md) – stream the facts about the device

## Types

* [`mod.sys.register_manager_request`](types/mod.sys.register_manager_request.md) – the registration an app sends to become the manager
* [`mod.sys.policy_binding`](types/mod.sys.policy_binding.md) – the wire form of one policy binding, which the node ignores
* [`mod.sys.device_class`](types/mod.sys.device_class.md) – the class of device the astrald build is made for
* [`mod.sys.device_os`](types/mod.sys.device_os.md) – the operating system family
* [`mod.sys.device_arch`](types/mod.sys.device_arch.md) – the CPU architecture
* [`mod.sys.os_version`](types/mod.sys.os_version.md) – the operating system release
* [`mod.sys.hardware`](types/mod.sys.hardware.md) – the CPU count and the total memory
* [`mod.sys.power_source`](types/mod.sys.power_source.md) – where the device draws power
* [`mod.sys.battery`](types/mod.sys.battery.md) – the charge and the state of the battery
* [`mod.sys.astrald_version`](types/mod.sys.astrald_version.md) – the astrald build the node runs
