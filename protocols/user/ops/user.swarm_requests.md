# user.swarm_requests

Stream every request in SwarmState with its status, in the order this node indexed the requests, terminated by `eos`.

A request is one of six kinds. Each kind has a signed form in SwarmState:

* a contract request, [`mod.user.signed_contract_request`](../types/mod.user.signed_contract_request.md);
* an expel request, [`mod.user.signed_expel_request`](../types/mod.user.signed_expel_request.md);
* a join request, [`mod.user.signed_join_request`](../types/mod.user.signed_join_request.md);
* an app registration request, `mod.apphost.signed_register_identity_request`;
* an app request, `mod.apphost.signed_app_request`;
* a request to join an app group, `mod.apphost.signed_app_group_join_request`.

The status of a request is derived from SwarmState at the time of the call and never stored. It is one of:

* `fulfilled` – SwarmState holds a result of the request. The result of a contract request, a join request, a request to join an app group or an app registration request is a `mod.auth.signed_contract` that names the request as `RequestID` and has the identity the request is for as `Subject`: the identity of a contract request, the joiner of a join request, the filer of a request to join an app group, the filer of an app registration request. An app request has no result, so it is `open` until its `Timeout` and `expired` after it. The result of an expel request is a `mod.user.signed_expulsion` that names the request as `RequestID` and has the request's subject as `Subject`.
* `expired` – The request's `Timeout` has passed and SwarmState holds no result.
* `open` – The request has no result and its `Timeout` has not passed.

A result counts after the `Timeout` too. An answer to a request ([`user.answer_request`](user.answer_request.md)), an approval or a decline, leaves the status as it is.

## Authorization

Asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{}` before it reads SwarmState. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

This operation takes no arguments. The operation streams every request whatever its status. The earlier `all` argument is removed; the operation ignores it.

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller is not authorized.
* For each request, three objects in this order:
  * an `object_id.sha256`, the request's entry ID, which [`user.answer_request`](user.answer_request.md) takes as `id`;
  * a [`mod.user.request_status`](../types/mod.user.request_status.md), the request's status;
  * the stored request, in one of the four signed forms above.
* An `eos` object terminating the stream.

Right after a start, the operation authorizes the caller, then waits until this node has loaded SwarmState. Until the node has built its ban set, every caller but the user and this node is answered `not permitted`.

## Examples

```shellsession
$ astral-query user.swarm_requests -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"mod.user.request_status","Object":"open"}
{"Type":"mod.user.signed_join_request","Object":{"JoinRequest":{"Joiner":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Carrier":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Powers":["manage_user_data"],"FiledAt":"2026-12-09T10:00:00Z","Timeout":"2026-12-09T11:00:00Z"},"CarrierSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
{"Type":"eos","Object":""}
```
