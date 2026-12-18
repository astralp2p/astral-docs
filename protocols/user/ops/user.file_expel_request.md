# user.file_expel_request

Ask the user to expel the named node, by filing an expel request in SwarmState, and wait for the outcome. The request is a [`mod.user.signed_expel_request`](../types/mod.user.signed_expel_request.md) that this node signs, with a `Timeout` 1 hour after its `FiledAt`. SwarmState admits it only while this node is a member of the swarm. The user answers it with [`user.answer_request`](user.answer_request.md): only the user approves, and the answer is the [`mod.user.signed_expulsion`](../types/mod.user.signed_expulsion.md) that the user key signs ([`mod.user.expel_node_action`](../types/mod.user.expel_node_action.md)). [`mod.user.file_expel_request_action`](../types/mod.user.file_expel_request_action.md) grants no expulsion: the user's answer decides.

The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`. The request carries this node's signature, so a node that relays the query as this node could otherwise file one.

The operation refuses the query in these cases, in this order:

* The origin is `network`: answered `origin not allowed: network`.
* The node has no active contract: answered `no active contract`. The operation waits until the node has loaded SwarmState first.
* `identity` does not resolve: answered `unknown identity`.
* `identity` resolves to the anonymous identity: answered `zero identity`.
* `identity` names the swarm's user: answered `cannot expel the swarm user`.
* The caller is not authorized: answered `not permitted`. `identity` is resolved before the caller is authorized.

`identity` may name this node: a node may file a request to expel itself, and the user's approval bans it as any other.

The operation sends these objects, in order:

1. The request's entry ID, an `object_id.sha256`.
2. Each answer to the request, as SwarmState receives it: a `mod.user.signed_approval` or a `mod.user.signed_decline`. An answer does not end the wait.
3. The `mod.user.signed_expulsion` that names the request as its `RequestID` and the named node as its `Subject`, then `eos`.

This node reuses the open expel request it filed for the named node, and files a new one otherwise. A request is open until its `Timeout` passes or SwarmState holds its result. A caller that calls again, after a dropped connection or a restart, re-attaches to the same request. A new request needs room under a cap: this node files at most 16 open expel requests. An expired or fulfilled request counts toward no cap.

The wait ends when the caller disconnects, or when the request's `Timeout` passes. A decline does not end it: the user may still approve the request until its `Timeout`. After the expulsion enters SwarmState, every node that holds it bans the named node, as for [`user.expel`](user.expel.md).

The default gate admits `user.file_expel_request` on a `claimed` node from a session with a token, and refuses it on a `fresh` or `unclaimed` node and from a session without a token ([Gate](../../apphost/README.md#gate)).

## Sequence

The diagram draws a request the user approves. Dotted arrows are the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)). The user answers with [`user.answer_request`](user.answer_request.md#sequence) on a node that holds the user key, drawn in that node's lane.

```text
Caller                         Filing node                  User key holder
  |                               |                             |
  |-- user.file_expel_request --->|                             |
  |                               | checks the query; files or  |
  |                               | reuses the expel request    |
  |<-- the request ID ------------|                             |
  |<-- each answer, as it comes --|                             |
  |                               |.. sync ....................>|
  |                               |                             | the user:
  |                               |                             | answer_request
  |                               |                             | approve; the
  |                               |                             | user key signs
  |                               |                             | the expulsion
  |                               |<.. sync ....................|
  |<-- the expulsion, eos --------|                             |
```

When the request's `Timeout` passes before the expulsion reaches this node, the operation answers `request expired` in place of the expulsion. From the user's signature on, the ban runs as the [`user.expel`](user.expel.md#sequence) diagram draws it from step (1), on every node that stores the expulsion. The node that signs it pushes it to X only when it is linked with X. [User State, A request's life](../../../topics/user-state.md#a-requests-life) draws the status of the request.

## Authorization

Asks [`mod.user.file_expel_request_action`](../types/mod.user.file_expel_request_action.md)`{SubjectID}`, with the node `identity` names as `SubjectID`, before it files or reuses the request. If no row passes, it returns `error_message` `not permitted`. A query of origin `network` is answered `origin not allowed: network` before the ask.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* identity (string8, required) – The node to expel, given as a hex public key or a name resolved via the directory.
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `error_message` reading `no active contract` if the node has no active contract.
* An `error_message` reading `unknown identity` if `identity` does not resolve.
* An `error_message` reading `zero identity` if `identity` resolves to the anonymous identity.
* An `error_message` reading `cannot expel the swarm user` if `identity` names the user.
* An `error_message` reading `too many open expel requests` if a new request would pass the cap.
* An `error_message` reading `request expired` if the request's `Timeout` passes before SwarmState holds the expulsion.
* An `error_message` if the request cannot be signed or SwarmState refuses it.
* The objects listed above, ended by an `eos` object.

## Examples

```shellsession
$ astral-query user.file_expel_request -identity 03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6 -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"mod.user.signed_expulsion","Object":{...}}
{"Type":"eos","Object":""}
```
