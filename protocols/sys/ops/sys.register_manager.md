# sys.register_manager

Provision a fresh App identity and appoint it the node's
[manager](../README.md#manager). The operation provisions the identity as
[`apphost.register`](../../apphost/ops/apphost.register.md) does: a new keypair, the node's
[hosted_app contract](../../apphost/types/mod.apphost.hosted_app_action.md) to the new identity,
and an access token. The node then
records the appointment. Only a `fresh` node ([Node states](../README.md#node-states))
appoints a manager. Local-only — a query from the network is answered
`origin not allowed: network`.

After accepting the query, the operation reads one
[`mod.sys.register_manager_request`](../types/mod.sys.register_manager_request.md)
from the channel. `Name` means what it means in a
[`mod.apphost.register_request`](../../apphost/types/mod.apphost.register_request.md).
`ContractPermits` are the manager's permits. `Policies` must be empty: policies
are removed, and a node answers the requests in SwarmState with
[`user.answer_request`](../../user/ops/user.answer_request.md).

The operation checks the request before it changes anything:

* Every permit of `ContractPermits` passes the permit check of
  [Permits](../../apphost/README.md#permits).
* The request binds no policy.

No contract request is filed: the `fresh` node is its own root and signs one
node→manager contract holding every permit of `ContractPermits`, and signs none
when the list is empty. The contract expires with the access token. Like every
app the node hosts, the manager holds
[`mod.auth.serve_apps_action`](../../auth/types/mod.auth.serve_apps_action.md)
and
[`mod.auth.use_blueprints_action`](../../auth/types/mod.auth.use_blueprints_action.md)
through node-local handlers, not through the contract. By its appointment it
also holds
[`mod.auth.admin_manage_apps_action`](../../auth/types/mod.auth.admin_manage_apps_action.md)
on this node for a query that originates here, which no permit of
`ContractPermits` may carry.
`ContractPermits` may hold
[`mod.auth.sudo_action`](../../auth/types/mod.auth.sudo_action.md): the node
signs it, although
[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
refuses it.

The node writes the manager record at `/mod/sys/manager` last and answers
the access token. The node is then `unclaimed`. A failure before the record is
written leaves the node `fresh`.

Calls run one at a time. Of two concurrent calls on a `fresh` node, one
appoints the manager and the other answers `node is not fresh`.

The default gate admits `sys.register_manager`, with a token or without,
on a `fresh` and on a `claimed` node, and refuses it on an `unclaimed` node
([Gate](../../apphost/README.md#gate)). A `claimed` node answers `node is not fresh`.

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
* An `error_message` object reading `invalid permit: <action>: <detail>`, or
  `invalid permit: missing action`, if a permit fails the check.
* An `error_message` object reading `action not requestable: <action>` if a
  permit names an action that no request may ask for, other than
  `mod.auth.sudo_action`
  ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)
  lists them).
* An `error_message` object reading `policies are removed: send no Policies` if
  `Policies` is not empty.
* An `error_message` object reading `node is not fresh` if the node has a
  manager, has an active contract, or has held one before.
* An `error_message` object if any later step failed. The node stays `fresh`.
* An `apphost.access_token` object containing the manager's token.

The operation checks the request before it checks the node state.

## Examples

```shellsession
$ echo '{"Type":"mod.sys.register_manager_request","Object":{"Name":"control-plane","ContractPermits":[{"Action":"mod.user.see_swarm_action"}],"Policies":[]}}' | astral-query sys.register_manager -in json -out json
{"Type":"apphost.access_token","Object":{"Identity":"03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f","Token":"b9c2e1a3d4f5867a","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
```

A node that is not fresh:

```shellsession
$ echo '{"Type":"mod.sys.register_manager_request","Object":{"Name":"control-plane","ContractPermits":[],"Policies":[]}}' | astral-query sys.register_manager -in json -out json
{"Type":"error_message","Object":"node is not fresh"}
```
