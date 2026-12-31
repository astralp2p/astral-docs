# sys.register_manager

Provision a fresh App identity and appoint it the node's
[manager](../README.md#manager). The operation provisions the identity as
[`apphost.register`](../../apphost/ops/apphost.register.md) does: a new keypair, the
node's hosting contract to the new identity, and an access token. The node then
records the appointment. Only a `fresh` node ([Node states](../README.md#node-states))
appoints a manager. Local-only — a query from the network is answered
`origin not allowed: network`.

After accepting the query, the operation reads one
[`mod.sys.register_manager_request`](../types/mod.sys.register_manager_request.md)
from the channel. `Name` means what it means in a
[`mod.apphost.register_request`](../../apphost/types/mod.apphost.register_request.md).
`ContractPermits` are the clauses the manager asks for. The node ignores `Policies`, which a manager sends empty: policies
are removed, and a node answers the requests in SwarmState with
[`user.answer_request`](../../user/ops/user.answer_request.md).

The operation checks the request before it changes anything:

* Every clause of `ContractPermits` passes the clause check of
  [Clauses](../../apphost/README.md#clauses), as a clause of
  [`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md) does: it names an
  action of a registered type. A role is refused.
* The request binds no policy.

No contract request is filed: the node signs the manager's contracts itself, and the
manager's hosting contract carries every clause of `ContractPermits` beside the
[`mod.apphost.hosted_identity_role`](../../apphost/types/mod.apphost.hosted_identity_role.md)
clause that every hosting contract carries. The node is the issuer. Its rows answer for the direct caller alone, but it holds two
[chain roots](../../auth/README.md#chain-roots): [`mod.vfs.owner_role`](../../vfs/types/mod.vfs.owner_role.md)
for its own VFSes, among them its VFS `swarmstate`, which holds SwarmState, and, once it holds the swarm manager role, the
[swarm trusted member role](../../user/types/mod.user.swarm_trusted_member_role.md). A clause of
`ContractPermits` therefore grants what those two answer: `mod.vfs.read_action` and
`mod.vfs.write_action` that cover the node's own VFSes, and, on a claimed node, object read, object
search and `mod.vfs.read_action` on any VFS. A `mod.vfs.write_action` clause that lists the node's
identity lets the manager write every VFS of the node, and one that lists a
[`mod.vfs.ref`](../../vfs/types/mod.vfs.ref.md) of the node lets it write that VFS alone. A clause also grants what an active contract to the node carries with a `Delegation` of 1 or more.
It grants what the [external authority](../../auth/README.md#external-authority) allows the node, too.
Every other clause is accepted and grants nothing. The manager's powers come from its appointment, so it sends `ContractPermits` empty. The hosted identity role backs the actions the
manager takes as itself, as it does for every app the node hosts: registering handlers,
advertising services, reading and registering blueprints, and registering describers, finders,
searchers and indexers. By its appointment the manager also passes the actions listed under
[Manager](../README.md#manager), which no clause of `ContractPermits` may carry. A clause of
`ContractPermits` for [`mod.crypto.register_signer_action`](../../crypto/types/mod.crypto.register_signer_action.md)
is accepted and grants nothing by a chain root: none answers it. The manager registers signers while the node is
`unclaimed` through its own row. No clause carries
[`mod.shell.sudo_action`](../../shell/types/mod.shell.sudo_action.md) either: the manager acts as
the node for a local query through a row of the sys module, which names the manager and the node
alone.

The node writes the manager record at `/mod/sys/manager` last and answers
the access token. The node is then `unclaimed`. A failure before the record is
written leaves the node `fresh`.

Calls run one at a time. Of two concurrent calls on a `fresh` node, one
appoints the manager and the other answers `node is not fresh`.

The default gate admits `sys.register_manager`, with a token or without,
on a `fresh` and on a `claimed` node, and refuses it on an `unclaimed` node
([Gate](../../apphost/README.md#gate)). A `claimed` node answers `node is not fresh`.

## Authorization

Asks no action: only a `fresh` node answers, and the first caller becomes the manager, so the node's state is the one gate. A query over a link is refused first, with `origin not allowed: network`. A node that is not `fresh` answers `node is not fresh`.

## Arguments

* in (string8) – Input format.
* out (string8) – Output format.

The request travels as the channel's single input object.

A channel that closes before the input object arrives receives no answer, and
no identity is minted. `astral-query` keeps the channel open after stdin ends
([Ending input](../../../tools/astral-query.md#ending-input)).

## Returned objects

The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query
  arrived over a link.
* An `error_message` object reading `unexpected object: <type>` if the input
  object is not a `mod.sys.register_manager_request`, for example
  `unexpected object: eos` for an `eos`.
* An `error_message` object reading `invalid clause: <type>: <detail>`, or
  `invalid clause: missing type`, if a clause fails the check.
* An `error_message` object reading `invalid clause: <type>: a role is not requestable` if a
  clause names a role
  ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
  answers the same).
* An `error_message` object reading `node is not fresh` if the node has a
  manager, has an active contract, or has held one before.
* An `error_message` object if any later step failed. The node stays `fresh`.
* An `apphost.access_token` object containing the manager's token.

The operation checks the node state before it checks the clauses, so a node that
is not `fresh` answers `node is not fresh` to a request with an invalid clause too.

## Examples

```shellsession
$ echo '{"Type":"mod.sys.register_manager_request","Object":{"Name":"control-plane","ContractPermits":[],"Policies":[]}}' | astral-query sys.register_manager -in json -out json
{"Type":"apphost.access_token","Object":{"Identity":"03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f","Token":"b9c2e1a3d4f5867a","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
```

A node that is not fresh:

```shellsession
$ echo '{"Type":"mod.sys.register_manager_request","Object":{"Name":"control-plane","ContractPermits":[],"Policies":[]}}' | astral-query sys.register_manager -in json -out json
{"Type":"error_message","Object":"node is not fresh"}
```
