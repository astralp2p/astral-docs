# apphost.join_group

Ask the swarm to let the calling app into an app group. Used by an app that this node hosts. The node files a [`mod.apphost.signed_app_group_join_request`](../types/mod.apphost.signed_app_group_join_request.md) in SwarmState, with the caller as `FiledBy`, signed with the key it minted for the app. The user or a swarm manager answers it with [`user.answer_request`](../../user/ops/user.answer_request.md). No node approves one on its own.

An approval ends in a contract from the approver to the app that carries [`mod.apphost.app_group_member_role`](../types/mod.apphost.app_group_member_role.md) for the group and names the request as its `RequestID`.

The operation finds the group by its name, its ID or both, in the SwarmState of this node. With no such group it answers an error, and nothing is filed. An app that has once chosen a group keeps its ID and joins by it: a name may move to another group ([apphost, App groups](../README.md#app-groups)). A group that another node created exists here once the two have synced.

The node re-attaches instead of filing again when SwarmState holds an open request of the app for the same group and no result of it. One app holds at most 4 requests whose `Timeout` has not passed, answered or not.

After filing, the operation sends the request's entry ID and waits while the caller stays connected. It sends each answer to the request as SwarmState receives it, and ends with the result. A decline is an answer and does not end the wait: only the result, or the request's `Timeout` 1 hour after its `FiledAt`, ends it. An outcome reached while nobody waits stays in SwarmState. The app then finds itself in the group with [`apphost.list_group`](apphost.list_group.md) and `joined`.

A node without a user has no SwarmState and answers `this node has no user`. The default gate refuses the operation on an `unclaimed` or a `fresh` node first ([Gate](../README.md#gate)).

## Authorization

Asks [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md)`{}` before it looks for the group. If no row passes, it returns `error_message` `not permitted`. The operation answers a query of origin `network` with `origin not allowed: network`, and a query from a web page, one that carries a web origin, with `origin not allowed: <origin>`: a request records no origin, so its approver cannot tell a page from the app. The node identity, which a local query that carries no identity runs as, is answered `not permitted`.

| Module | Who passes? |
|--------|-------------|
| apphost | `actor == Node` |
| apphost | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

Then asks [`mod.apphost.app_group_member_role`](../types/mod.apphost.app_group_member_role.md)`{GroupID}` for the caller. An app that passes is already a member, and the operation files nothing.

## Arguments

* name (string8) – The name of the group, as [`apphost.list_group`](apphost.list_group.md) answers it.
* id (object_id) – The ID of the group. At least one of `name` and `id` is required, and with both the group must have both.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link, or `origin not allowed: <origin>` if it carries a web origin.
* An `error_message` reading `not permitted` if the caller does not hold the hosted identity role, or is the node identity.
* An `error_message` reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` reading `app group not found` if no group has the name and the ID, or the query names neither. Nothing is filed.
* An `error_message` reading `already a member of the app group` if the caller is a member. Nothing is filed.
* An `error_message` reading `too many open requests to join an app group` if a new request would pass the cap. Nothing is filed.
* An `error_message` if the request cannot be signed or SwarmState refuses it.
* Otherwise, an `object_id.sha256` object, the request's entry ID, followed by any number of the answers `mod.user.signed_approval`, `mod.user.signed_decline`, `mod.user.signed_contract_proposal` and `mod.user.contract_signature`, followed by one of:
  * A [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md) object, the contract that has the app as `Subject` and names the request.
  * An `error_message` object reading `request expired` if the request's `Timeout` passed with no result.

## Examples

```shellsession
$ astral-query apphost.join_group -name "Home wiki" -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"mod.user.signed_contract_proposal","Object":{"ContractProposal":{"Contract":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Clauses":[{"Type":"mod.apphost.app_group_member_role","Constraints":[{"Type":"object_id.sha256","Object":"data1..."}],"Delegation":0}],"ExpiresAt":"2027-05-27T12:00:00+02:00","RequestID":"data1..."},"ProposedBy":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"},"ProposedBySig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"mod.user.contract_signature","Object":{"ProposalID":"data1...","Signer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Sig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"mod.user.contract_signature","Object":{"ProposalID":"data1...","Signer":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Sig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"mod.auth.signed_contract","Object":{"Contract":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Clauses":[{"Type":"mod.apphost.app_group_member_role","Constraints":[{"Type":"object_id.sha256","Object":"data1..."}],"Delegation":0}],"ExpiresAt":"2027-05-27T12:00:00+02:00","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"},"SubjectSig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

A group that does not exist:

```shellsession
$ astral-query apphost.join_group -name "Work wiki" -out json
{"Type":"error_message","Object":"app group not found"}
```
