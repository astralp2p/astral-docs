# apphost.request_contract

Ask for clauses for the calling app. Used by an app that this node hosts and that needs an action its hosting contract does not give it. The operation answers a contract from this node to the app. For an [action of an app](../../auth/README.md#actions-of-an-app) this node [issues it itself](#actions-of-an-app). For any other action the swarm approves it, and the clauses arrive as a chain of two contracts: one to this node, and one from this node to the app.

The requester is the identity of the caller.

A node without a user has no SwarmState and answers an `error_message`. The default gate refuses the operation on an `unclaimed` or a `fresh` node first, and refuses a session without a token ([Gate](../README.md#gate)).

After accepting the query, the operation reads
[`mod.auth.clause`](../../auth/types/mod.auth.clause.md) objects from the
channel until an `eos`. Each clause carries its constraints. The operation sets the `Delegation` of each clause to zero, since the app's contract carries its clauses undelegable. It then checks every clause before it files anything. A clause is valid when it names a role or an action the node knows ([auth, Kinds of type](../../auth/README.md#kinds-of-type)). The operation refuses a role, since the host issues the roles an app holds. It refuses a call that asks for actions of apps and for actions compiled into the node at once. It does not ask whether an approver can root the clause: only a clause that a [chain root](../../auth/README.md#chain-roots) answers for the approver is ever approved, so an app asks for what the swarm can give it: reads of objects and of any VFS ([`mod.vfs.read_action`](../../vfs/types/mod.vfs.read_action.md), [`mod.objects.read_object_action`](../../objects/types/mod.objects.read_object_action.md), [`mod.objects.search_object_action`](../../objects/types/mod.objects.search_object_action.md)), approved by the user or a swarm manager, and writes of the VFSes a clause names ([`mod.vfs.write_action`](../../vfs/types/mod.vfs.write_action.md)), approved by the user alone.

* A clause with no type is answered `invalid clause: missing type`, and one with an unknown type `invalid clause: <type>: unknown type`. A bare role check is answered `invalid clause: <type>: a bare role check is not a role`. Constraints that the action does not evaluate are answered `invalid clause: <type>: takes no constraints`.
* A clause for a role is answered `invalid clause: <type>: a role is not requestable`.
* Clauses for actions of apps beside clauses for other actions are answered `actions of apps and actions of the node need separate requests`.
* A constraint of a type the node does not know is answered `invalid clause: <type>: constraint <constraint type>: unknown type`.

## Actions of an app

A node that holds the [swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) role, which a [swarm manager](../../user/types/mod.user.swarm_manager_role.md) holds too, issues the contract itself, to any app it hosts. Any other node answers `not permitted`. The node files no request, and asks neither an approver nor the [external authority](../../auth/README.md#external-authority) of the action. The contract lends what that authority allows this node: each node that uses the contract asks its own authority about this node, with the constraints of the clause.

The operation answers a live contract it issued to the app earlier with the same set of clauses, in any order, that has more than 1 day left. Otherwise it signs a new one, valid for 7 days, as this node and as the app, and adds it to SwarmState. The contract names no `RequestID`.

An app holds at most 16 live contracts of this kind. A call that needs one more is answered `too many issued contracts`.

## Actions of the node

When a live chain covers the clauses, the operation answers it at once, with no request: a contract from this node to the app that holds each clause and names a request as its `RequestID`, whose parent link is active too. The parent link is a contract to this node, from the user or a swarm member, that names the same request. A node that holds the [swarm manager](../../user/types/mod.user.swarm_manager_role.md) role answers such a link without a check of its parent link. The link grants what the node's own chain roots answer: reads of objects and of any VFS, and reads and writes of its own VFSes. It also grants a clause that an active contract to the node carries with a `Delegation` of 1 or more, such as a write the user approved. For any other clause the link grants only what the [external authority](../../auth/README.md#external-authority) allows the node.

Otherwise the node files a
[`mod.user.signed_contract_request`](../../user/types/mod.user.signed_contract_request.md)
in SwarmState: filed and signed by this node, naming the app as `Identity`, carrying the clauses, with a `Timeout` 1 hour after `FiledAt`. The node re-attaches instead of filing again when it filed an open request for the same app with the same set of clauses, in any order, and SwarmState holds no result of it.

The node caps the open requests it filed: those whose `Timeout` has not passed, answered or not. A request that would pass a cap is not filed and is answered `too many open contract requests`:

* at most 4 open requests for one app;
* at most 16 open requests for the node.

After filing, the operation sends the request's entry ID and waits while the caller stays connected. It sends each answer to the request as SwarmState receives it, and ends with the result: a contract that has the app as `Subject` and names the request as `RequestID`, the link from this node to the app. A decline of the request is an answer, and it does not end the wait: only the result, or the request's `Timeout`, ends it. A caller that disconnects calls again with the same clauses: the operation answers the same request, then the outcome as soon as there is one. An outcome reached while nobody waits stays in SwarmState, and the next call answers it at once while the chain is live.

## Authorization

Asks [`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md)`{}` before it reads the clauses. If no row passes, it returns `error_message` `not permitted`. For actions of apps, after it checks the clauses, asks [`mod.user.swarm_trusted_member_role`](../../user/types/mod.user.swarm_trusted_member_role.md)`{}` for this node. If no row passes, it returns `error_message` `not permitted`. For actions of the node, after it checks the clauses, asks [`mod.user.swarm_manager_role`](../../user/types/mod.user.swarm_manager_role.md)`{}` for this node, before it answers a live link without its parent link. If no row passes, it answers a live link only when its parent link is active too, and files a request otherwise. The operation answers a query of origin `network` with `origin not allowed: network`. A query from a web page, one that carries a web origin, is answered `origin not allowed: <origin>`: a contract request records no origin, so its approver cannot tell a page from the app. The node identity, which a local query that carries no identity runs as, is answered `not permitted`.

**[`mod.apphost.hosted_identity_role`](../types/mod.apphost.hosted_identity_role.md)**

| Module | Who passes? |
|--------|-------------|
| apphost | `actor == Node` |
| apphost | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

**[`mod.user.swarm_trusted_member_role`](../../user/types/mod.user.swarm_trusted_member_role.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

**[`mod.user.swarm_manager_role`](../../user/types/mod.user.swarm_manager_role.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

## Arguments

* in (string8) – Input format.
* out (string8) – Output format.

The clauses travel as the channel's input objects, ended by `eos`. A channel
that closes before the `eos` arrives receives no answer, and nothing is filed.

## Returned objects

The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query
  arrived over a link, or `origin not allowed: <origin>` if it carries a web origin.
* An `error_message` object reading `not permitted` if the caller does not hold the hosted identity role, or is the node identity, or if it asks for an action of an app and this node does not hold the swarm trusted member role.
* An `error_message` object reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` object reading `unexpected object: <type>` if an input
  object is neither a `mod.auth.clause` nor an `eos`.
* An `error_message` object reading `no permits asked` if no clause arrives
  before the `eos`.
* An `error_message` object reading `invalid clause: <type>: <detail>`,
  or `invalid clause: missing type`, if a clause fails the check. Nothing is
  filed.
* An `error_message` object reading `actions of apps and actions of the node need
  separate requests` if the clauses ask for both.
* An `error_message` object reading `too many issued contracts` if the app holds
  16 live contracts for actions of apps and needs another.
* An `error_message` object reading `too many open contract requests` if a new
  request would pass a cap. Nothing is filed.
* An `error_message` object if the request cannot be filed.
* A `mod.auth.signed_contract` object, the contract from this node to the app, when the clauses are for actions of apps, or when a live chain covers them.
* Otherwise, an `object_id.sha256` object, the request's entry ID, followed by any number of the answers `mod.user.signed_approval`, `mod.user.signed_decline`, `mod.user.signed_contract_proposal` and `mod.user.contract_signature`, followed by one of:
  * A `mod.auth.signed_contract` object, the contract that has the app as
    `Subject` and names the request.
  * An `error_message` object reading `request expired` if the
    request's `Timeout` passed with no result.

The operation accepts the query before it files, so a refused request receives
an `error_message` rather than a rejection.

## Examples

Read of every VFS of one identity, with the chain live:

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.clause","Object":{"Type":"mod.vfs.read_action","Constraints":[{"Type":"identity","Object":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f"}],"Delegation":0}}' '{"Type":"eos","Object":""}' | astral-query apphost.request_contract -in json -out json
{"Type":"mod.auth.signed_contract","Object":{"Contract":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Clauses":[{"Type":"mod.vfs.read_action","Constraints":[{"Type":"identity","Object":"02bef8840eb35ef2ae3c83c07cb5779278904f99cb4103f71e37cc69931ae5e15f"}],"Delegation":0}],"ExpiresAt":"2027-05-27T12:00:00+02:00","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"},"SubjectSig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

A request that is declined and not answered again:

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.clause","Object":{"Type":"mod.objects.read_object_action"}}' '{"Type":"eos","Object":""}' | astral-query apphost.request_contract -in json -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"error_message","Object":"request expired"}
```

A clause for a role, here the swarm member role:

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.clause","Object":{"Type":"mod.user.swarm_member_role"}}' '{"Type":"eos","Object":""}' | astral-query apphost.request_contract -in json -out json
{"Type":"error_message","Object":"invalid clause: mod.user.swarm_member_role: a role is not requestable"}
```

An action of an app:

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.clause","Object":{"Type":"wiki.edit_page_action"}}' '{"Type":"eos","Object":""}' | astral-query apphost.request_contract -in json -out json
{"Type":"mod.auth.signed_contract","Object":{"Contract":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Clauses":[{"Type":"wiki.edit_page_action","Constraints":null,"Delegation":0}],"ExpiresAt":"2027-01-07T12:00:00+02:00","RequestID":null},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"},"SubjectSig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```
