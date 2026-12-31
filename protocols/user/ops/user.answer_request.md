# user.answer_request

Answer a request stored in SwarmState with an approval or a decline, add the answer to SwarmState, and return it. `approve` signs the answer that fits the kind of the request. `decline` signs a [`mod.user.signed_decline`](../types/mod.user.signed_decline.md), for a request of any kind. The argument `as` names the key that signs: `node`, the default, signs with this node's key, and `user` signs with the user key. The node holds the user key, or reaches it through a signer binding ([`crypto.register_signer`](../../crypto/ops/crypto.register_signer.md)): a Coldcard signs after the user presses the device. A node that cannot sign with the key `as` names answers an error that ends in `no signing scheme available for key <key>: ...`, and the operation writes nothing.

The operation waits until this node has loaded SwarmState, then looks up the request. It answers `swarm state holds no request with this id` when `id` names no stored request. It answers `request expired` when the request's `Timeout` has passed at the time of the call, whatever its status, and `request filed in the future` when the request's `FiledAt` is later than the time of the call, whatever its kind. An answer does not change the request's status ([`user.swarm_requests`](user.swarm_requests.md)). Answers run one at a time, so two calls for one request return the same answer.

`as=node` on a node that does not hold the [swarm manager](../types/mod.user.swarm_manager_role.md) role is answered `no power` for an app request and for a request to join an app group, whoever calls. The approve action decides who may decline because the signer's decline ends the automatic answer of the signer to the request, and a decline of the swarm user ends the automatic answer of every node. The operation returns the signer's decline of the request when SwarmState holds one, and signs a new one otherwise.

An `approve` answers by the kind of the request:

* An app registration request, `mod.apphost.signed_register_identity_request`: the action is `mod.apphost.approve_app_registration_action`. The answer is a [`mod.user.signed_approval`](../types/mod.user.signed_approval.md) that the signer signs. `SelfApproves(RequestID)` holds for a request this node filed, while the `register_auto_approve` setting of the `apphost` module is on. The setting is off by default. An approval is checked against its issuer when it is read, and the issuer is the signer. With `as=user` the approval is issued by the user.
* An app request, `mod.apphost.signed_app_request`: the signer must hold [`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md). The answer is a [`mod.user.signed_approval`](../types/mod.user.signed_approval.md) that the signer signs. Apps see an approval only when its issuer holds the role, and the issuer is the signer: with `as=user` the approval is issued by the user. The request is never fulfilled: the app reads its outcome from the answers it may see ([apphost, App requests](../../apphost/README.md#app-requests)).
* A request to join an app group, `mod.apphost.signed_app_group_join_request`: the signer must hold [`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md). The answer is three entries, added in this order: a `mod.user.signed_approval` that the signer signs, the [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md) of the contract from the signer to the app, signed with this node's key, and the signer's `mod.user.contract_signature` on that contract as its issuer. The contract carries [`mod.apphost.app_group_member_role`](../../apphost/types/mod.apphost.app_group_member_role.md) for the request's `GroupID` and nothing else, and names the request as its `RequestID`. It expires as the contract that answers a contract request does. The operation returns the approval. The app's host signs the contract as its subject once the entries reach it. The operation answers `swarm state holds no app group of this request` while SwarmState lacks the group, and `no member hosts the app of this request` when the host of the app is a member no more.
* A join request, `mod.user.signed_join_request`: the action is [`mod.user.adopt_node_action`](../types/mod.user.adopt_node_action.md), for the request's `Joiner` and the roles of its `Powers`. The answer is the signer's signature on the Membership that answers the request, with the roles of the request's `Powers`, a `mod.user.contract_signature`. The signer is the issuer of the proposal that the request's carrier filed ([`user.carry_join`](user.carry_join.md)): the carrier picks the issuer, the user, or itself when it holds the swarm manager role and the request's `Powers` is empty or `manage_user_data`. The signer signs the contract of that proposal, and nothing else: the Membership, whose issuer, joiner, clauses and expiry are the ones the request fixes. A Coldcard signs after the user presses the device. With the joiner's signature on the same proposal, the user's signature completes the contract. Every node that holds both signatures assembles the `mod.auth.signed_contract`. A join request has no `mod.user.signed_approval`. The operation signs nothing for a joiner whose Membership in force SwarmState holds, unless SwarmState already holds the user's signature on the proposal, because a join never changes the powers of a node whose Membership is in force. A joiner whose memberships have all expired may join again. `as=user` signs with the user key and approves a proposal the user issued only, and `as=node` signs with this node's key and approves a proposal this node issued only: the user cannot approve a node-issued proposal. A signer that is not the issuer of the carrier's proposal finds none, and the operation answers `no proposal of the membership that answers the join request`. `as=node` is answered `no power` unless this node holds the action, as a holder of the swarm manager role. SwarmState never admits a join request whose carrier is its joiner ([`mod.user.join_request`](../types/mod.user.join_request.md)), so the operation answers `swarm state holds no request with this id` for one.
* A contract request, `mod.user.signed_contract_request`: the action is `mod.user.approve_contract_request_action`. `MayApprove(actor, RequestID)` holds when all of these hold:
  * The signer did not file the request.
  * The filer holds an active membership.
  * Each clause of the request is an action ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md) refuses a role) that the signer roots: a [chain root](../../auth/README.md#chain-roots) answers it for the signer as issuer of the contract link. The user and a swarm manager root reads of objects and of any VFS through the swarm trusted member role. The user also roots `mod.vfs.write_action` on any VFS, through its own row for it. Only `as=user` approves a request for a write. No other row of the signer roots anything. The approver asks each action without a VFS, so the VFS owner role answers none of them. A clause that the signer does not root is answered `no power`: nobody approves `mod.crypto.register_signer_action` or `mod.services.discover_service_action`.

  A node that auth does not allow the action, such as a node that does not hold the swarm manager role, answers `no power` for `as=node`, whoever calls. So does the node that filed the request: it answers its own request with `as=user` alone, and never with its own key.

  The answer is three entries, added in this order: a `mod.user.signed_approval` that the signer signs, the [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md) of the contract from the signer to the filer, and the signer's `mod.user.contract_signature` on that contract as its issuer. With `as=node` this node is the signer and the issuer. With `as=user` this node proposes the contract with its key, the issuer of the contract is the user, and the user key signs the approval and the contract as issuer. The contract holds every clause of the request, each with a `Delegation` of 1, and names the request as its `RequestID`. It expires 3650 days after the request's `FiledAt` at the latest. With `as=node` it expires no later than this node's Membership, and with `as=user` this node's Membership caps nothing. The operation returns the approval. The filer signs the contract as its subject once the entries reach it.
* An expel request, `mod.user.signed_expel_request`: the action is [`mod.user.expel_node_action`](../types/mod.user.expel_node_action.md), for the request's `Subject`. The answer is the `mod.user.signed_expulsion` that the user key signs for the request's subject, naming the request as its `RequestID`. It writes no approval. Only the user approves an expel request: `as=node` is answered `no power`: this node never holds the action. A key that a signer holds signs after the user presses the device. The expulsion bans the subject as [`user.expel`](user.expel.md) does. Every node linked with the subject pushes it there when it stores it, and this node dials no subject it is not linked with.

A node also answers some requests on its own, as itself, by the same rules and without this operation. It approves an open app registration only when it filed the request itself and the `register_auto_approve` setting of its `apphost` module is on; it approves no registration that another host filed, whatever role it holds. Any other registration, the host's own with the setting off included, waits for an answer of this operation: `as=user`, or `as=node` on a holder of the swarm manager role. A node that holds the swarm manager role approves an open contract request whose filer holds the role and whose clauses the node roots. A request for `mod.vfs.write_action` waits for `as=user`, whatever role its filer holds. It stops when SwarmState holds a decline of the request that this node or the swarm user issued. A contract request of a filer without the role waits for an answer of this operation: `as=user`, or `as=node` on a holder of the role that did not file it.

When SwarmState holds the signer's signature on the proposal of a join's Membership, the operation returns it and signs nothing. When it holds the signer's answer to a contract request, a request to join an app group or an expel request, the operation returns the entries it holds.

## Sequence

The diagram draws one call. A refusal writes nothing, and the operation answers it as [Returned objects](#returned-objects) lists it.

```text
Caller                    Node                              SwarmState
  |                         |                                 |
  |-- user.answer_request ->|                                 |
  |   id, answer and as     |                                 |
  |                         | waits until ready, answers one  |
  |                         | request at a time; refuses a    |
  |                         | caller auth does not allow, an  |
  |                         | unknown, expired or future      |
  |                         | request, and a signer without   |
  |                         | the approve action of its kind  |
  |                         |-- adds its entries, in order -->|
  |<-- the first entry -----|                                 |
```

The entries the node adds depend on the answer and on the kind of the request, and the diagram below splits them by both. Its names drop the `mod.user.` prefix of [`mod.user.signed_decline`](../types/mod.user.signed_decline.md), [`mod.user.signed_approval`](../types/mod.user.signed_approval.md), [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md), [`mod.user.contract_signature`](../types/mod.user.contract_signature.md) and [`mod.user.signed_expulsion`](../types/mod.user.signed_expulsion.md), and the `mod.auth.` prefix of [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md):

```text
answer
  +-- decline --> signed_decline, by the key that `as` names
  +-- approve, by the kind of the request
       +-- join request --> contract_signature by the issuer of the
       |                    carrier's proposal, the user key or this node's
       |                    key; no approval
       +-- expel request --> signed_expulsion by the user key that names
       |                     the request; no approval
       +-- contract request --> signed_approval by the signer,
       |                        signed_contract_proposal from the signer
       |                        to the filer, proposed by this node,
       |                        the signer's contract_signature on it
       +-- app registration or app request --> signed_approval by the signer
```

The entries reach the node that waits on the request, such as the carrier of a join or the filer of an expel request, by the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)). A decline does not end that wait. [User State, A request's life](../../../topics/user-state.md#a-requests-life) draws the status of the request, which no answer changes, and [Requests and answers](../README.md#requests-and-answers) states the rules.

## Authorization

Asks [`mod.user.answer_request_action`](../types/mod.user.answer_request_action.md)`{RequestID}` before it checks `answer` and `as` and looks up the request. If no row passes, it returns `error_message` `not permitted`, and the operation signs and writes nothing. Then, for `decline` as for `approve`, it asks the approve action of the request's kind for the signer that `as` names, never for the caller, before it signs. An app registration request: asks [`mod.apphost.approve_app_registration_action`](../../apphost/types/mod.apphost.approve_app_registration_action.md)`{RequestID}`. An app request: asks [`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md)`{}`. A join request: asks [`mod.user.adopt_node_action`](../types/mod.user.adopt_node_action.md)`{NodeID, Powers}`, with the request's `Joiner` and the roles of its `Powers`. A contract request: asks [`mod.user.approve_contract_request_action`](../types/mod.user.approve_contract_request_action.md)`{RequestID}`. An expel request: asks [`mod.user.expel_node_action`](../types/mod.user.expel_node_action.md)`{SubjectID}`, with the request's `Subject`. If no row passes, it returns `error_message` `no power`, and the operation signs and writes nothing.

**[`mod.user.answer_request_action`](../types/mod.user.answer_request_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser && IsLocalQuery(ctx)` |
| user | `actor == Node && IsLocalQuery(ctx)` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

**[`mod.apphost.approve_app_registration_action`](../../apphost/types/mod.apphost.approve_app_registration_action.md)**

| Module | Who passes? |
|--------|-------------|
| apphost | `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |
| apphost | `actor == Node && SelfApproves(RequestID)` |

**[`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

**[`mod.user.adopt_node_action`](../types/mod.user.adopt_node_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| user | `!Powers.Contains(swarm_manager_role)` && `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

**[`mod.user.approve_contract_request_action`](../types/mod.user.approve_contract_request_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `MayApprove(actor, RequestID)` && `actor` holds [`SwarmManagerRole`](../../user/types/mod.user.swarm_manager_role.md) |

**[`mod.user.expel_node_action`](../types/mod.user.expel_node_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |

## Arguments

* id (object_id.sha256, required) – The request's entry ID, as [`user.swarm_requests`](user.swarm_requests.md) streams it.
* answer (string8, required) – `approve` or `decline`.
* as (string8) – The key that signs the answer: `node` or `user`. Default `node`.

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the query arrived over a link, or has a caller other than this node, the swarm user and the manager.
* An `error_message` reading `invalid answer: want approve or decline` if `answer` is neither.
* An `error_message` reading `invalid as: want node or user` if `as` is neither, nor empty.
* An `error_message` reading `swarm state holds no request with this id` if `id` names no stored request.
* An `error_message` reading `request expired` if the request's `Timeout` has passed.
* An `error_message` reading `request filed in the future` if the request's `FiledAt` is later than the time of the call.
* An `error_message` reading `request kind not answerable` if the request is of a kind that has no answer action. The kinds of request SwarmState stores have one each, so no stored request is answered this way.
* An `error_message` reading `no power` if auth does not allow the signer the answer action of the request's kind, for `approve` and for `decline`: `as=node` on a join request when this node does not hold the swarm manager role, on an expel request, on a contract request this node filed, and on a node that auth does not allow the action. It carries the reason after a colon when an external authority, not a handler, allows the action and the request asks for a clause that no request may ask for. The handler itself refuses such a request with the bare `no power`.
* An `error_message` reading `sign the answer: no signing scheme available for key <key>: ...` if this node cannot sign with the key that `as` names. For a join it begins `sign the membership:`, and for an expel request it has no prefix. Nothing is written.
* An `error_message` reading `identity expelled from swarm` if the request is a join request and the user has expelled its joiner or its carrier.
* An `error_message` reading `no proposal of the membership that answers the join request` if the request is a join request and SwarmState holds no proposal of its Membership that the signer issued.
* An `error_message` reading `joiner has not signed its membership` if the request is a join request and the joiner has not signed the proposal of its Membership.
* An `error_message` reading `node is already a swarm member` if the request is a join request, SwarmState holds no signature of the user on its proposal, and SwarmState holds a membership of the joiner that is in force.
* An `error_message` reading `swarm state holds no app group of this request` or `no member hosts the app of this request` if the request is one to join an app group, and SwarmState lacks the group or the app's host is a member no more.
* An `error_message` reading `no active contract` or `cannot expel the swarm user` if the request is an expel request and the node has no active contract, or the request's subject is the user.
* An `error_message` if signing fails or SwarmState refuses the answer.
* The answer, which SwarmState holds too: for `decline` a `mod.user.signed_decline`; for `approve` of an app registration, a contract request, an app request or a request to join an app group a `mod.user.signed_approval`; for `approve` of a join the `mod.user.contract_signature` on the Membership; for `approve` of an expel request a `mod.user.signed_expulsion`.

A `mod.user.signed_approval` and a `mod.user.signed_decline` name the request's entry ID as `RequestID`, and the signer is their `Issuer`. A `mod.user.contract_signature` names the proposal's entry ID as `ProposalID`. A `mod.user.signed_expulsion` names the expel request's entry ID as `RequestID`.

## Examples

Approving an app registration, a contract request or an app request, as the node:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Approving an app request, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -as user -out json
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"02c4...","RequestID":"data1..."},"IssuerSig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

Approving a join, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -as user -out json
{"Type":"mod.user.contract_signature","Object":{"ProposalID":"data1...","Signer":"02c4...","Sig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

Approving an expel request, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -as user -out json
{"Type":"mod.user.signed_expulsion","Object":{"Expulsion":{"Issuer":"02c4...","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","ExpelledAt":"2026-12-09T10:00:00Z","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Declining, as the node:

```shellsession
$ astral-query user.answer_request -id data1... -answer decline -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```
