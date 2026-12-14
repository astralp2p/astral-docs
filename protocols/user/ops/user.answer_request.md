# user.answer_request

Answer a request stored in SwarmState with an approval or a decline, add the answer to SwarmState, and return it. `approve` signs the answer that fits the kind of the request. `decline` signs a [`mod.user.signed_decline`](../types/mod.user.signed_decline.md), for a request of any kind. `as` chooses the key that signs the answer: this node's key or the user key, never the caller's own ([Signers](#signers)). The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`.

The operation waits until this node has loaded SwarmState, then looks up the request. It answers `swarm state holds no request with this id` when `id` names no stored request. It answers `request expired` when the request's `Timeout` has passed at the time of the call, whatever its status, and `request filed in the future` when the request's `FiledAt` is later than the time of the call, whatever its kind. An answer does not change the request's status ([`user.swarm_requests`](user.swarm_requests.md)). Answers run one at a time, so two calls for one request return the same answer.

Both answers need an action that auth allows the caller: the approve action of the request's kind, for `decline` as for `approve`. A caller that auth does not allow it is answered `no power`, and the operation signs and writes nothing. The action decides who may decline because this node's decline ends the automatic answer of this node to the request, and a decline the user key signs ends the automatic answer of every node. The operation returns the chosen signer's decline of the request when SwarmState holds one, and signs a new one otherwise.

Besides the identities each kind names below, auth allows every approve action to this node's appointed [manager](../../sys/README.md#manager), for a query that originates on this node ([The manager](#the-manager)).

An `approve` answers by the kind of the request:

* An app registration request, `mod.apphost.signed_register_identity_request`: the action is `mod.apphost.approve_app_registration_action`. The answer is a [`mod.user.signed_approval`](../types/mod.user.signed_approval.md) that this node signs, or the user key with `as=user`. Auth allows the action to the user, to every node that holds [ManageSwarm](../types/mod.user.manage_swarm_action.md), and to an identity that holds it through a contract chain from either. It allows the action to this node alone, for a request this node filed, while the `register_self_approve` setting of the `apphost` module is on. The setting is off by default. The operation checks the signer's own power too, since an approval is checked against its issuer when it is read. A caller that may approve, with a signer that may not, is answered `no power`.
* A join request, `mod.user.signed_join_request`: the action is `mod.user.approve_join_action`. Auth allows it to the user, to every node other than this one that holds ManageSwarm, and to an identity that holds it through a contract chain from either. Only the user key answers it: with `as=node` the operation answers `no power`. The answer is the user's signature on the membership that answers the request, a `mod.user.contract_signature`. The user key signs the contract of the proposal that the request's carrier filed ([`user.carry_join`](user.carry_join.md)), and nothing else: its issuer, joiner, permit and expiry are the ones the request fixes. A Coldcard signs after the user presses the device. With the joiner's signature on the same proposal, the user's signature completes the membership. Every node that holds both signatures assembles the `mod.auth.signed_contract`. A join request has no `mod.user.signed_approval`. The operation signs nothing for a joiner whose membership in force SwarmState holds, unless SwarmState already holds the user's signature on the proposal: a node holds one Membership in force at a time, and a second adds nothing. A joiner whose memberships have all expired may join again. SwarmState never admits a join request whose carrier is its joiner ([`mod.user.join_request`](../types/mod.user.join_request.md)), so the operation answers `swarm state holds no request with this id` for one. A join whose membership the carrier issues, because the carrier holds ManageSwarm and adopts the joiner ([`user.adopt`](user.adopt.md)), needs no answer: the carrier signs it as the issuer with its node key, and the user key signs no proposal whose issuer is not the user.
* A contract request, `mod.user.signed_contract_request`: the action is `mod.user.approve_contract_request_action`. Auth allows it to the user, to every node that holds ManageSwarm, and to an identity that holds it through a contract chain from either, when all of these hold:
  * The caller did not file the request.
  * The filer holds an active membership.
  * Each permit of the request is one that a request may ask for ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)), and the caller or this node may issue its action, as the issuer of a contract link.

  The operation checks the signer's own power too: auth must allow the signer the action, this node with the node key and the user with `as=user`. A node that auth does not allow the action, such as a node that holds neither ManageSwarm nor a contract naming the action, answers `no power` for the node key, whoever calls. The answer is three entries, added in this order: a `mod.user.signed_approval` that the signer signs, the [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md) of the contract from the signer to the filer, and the signer's `mod.user.contract_signature` on that contract as its issuer. This node proposes the contract, with its node key, whoever signs it. The contract holds every permit of the request, each with a `Delegation` of 1, and names the request as its `RequestID`. It expires 3650 days after the request's `FiledAt` at the latest. A contract from this node expires no later than this node's ManageSwarm contract; a contract from the user has no such bound. The operation returns the approval. The filer signs the contract as its subject once the entries reach it. With `as=user` the chain of the grant runs from the app through its host to the user ([user, App grants](../README.md#app-grants)).

  With the node key, the filer's own node answers a request it filed in another way, when it holds ManageSwarm and may issue each permit of the request. The answer is a `mod.user.signed_approval` and a `mod.auth.signed_contract` from this node directly to the identity the request names, each permit with a `Delegation` of 0, signed by this node as both parties. A node that holds no key of that identity answers `no power`. The action refuses the filer as the caller, so the automatic answer of this node never approves its own request. The user's answer does. With `as=user` the filer's own node answers as any other node does, with a contract from the user to itself.
* An expel request, `mod.user.signed_expel_request`: the action is `mod.user.approve_expel_action`. Auth allows it to the user, to every node other than this one that holds ManageSwarm, and to an identity that holds it through a contract chain from either. Only the user key answers it: with `as=node` the operation answers `no power`. The answer is the `mod.user.signed_expulsion` that the user key signs for the request's subject, naming the request as its `RequestID`. It writes no approval. A key that a signer holds signs after the user presses the device. The expulsion bans the subject as [`user.expel`](user.expel.md) does. Every node linked with the subject pushes it there when it stores it, and this node dials no subject it is not linked with.

* An app request, [`mod.apphost.signed_custom_request`](../../apphost/types/mod.apphost.signed_custom_request.md): the action is [`mod.apphost.approve_custom_request_action`](../../apphost/types/mod.apphost.approve_custom_request_action.md), and the request's [level](../../apphost/types/mod.apphost.approver_level.md) decides who holds it. For a request of level `user`, auth allows it to the user and to an identity that holds it through a contract chain from the user, and only the user key answers it: with `as=node` the operation answers `no power`. For a request of level `manage_swarm`, auth allows it to the user and to every node that holds ManageSwarm, and the node key answers it by default. The operation checks the signer's own power too, as for a contract request. The answer is a `mod.user.signed_approval`. The operation also answers `the app is not hosted by the filer`, and signs nothing, when SwarmState holds no hosted_app contract from the request's filer to its app. The request's host closes the request with its result once the answer reaches it, and only on an answer whose issuer may answer at the request's level ([`mod.apphost.custom_request_result`](../../apphost/types/mod.apphost.custom_request_result.md)). The host acts on a decline the same way, so a decline of an app request ends it: decline a request of level `user` with `as=user`, since a node-key decline of it is a trace the host ignores.

A node also answers some requests on its own, as itself, by the same rules and without this operation. It approves an open app registration when auth allows this node to approve it. A node that holds ManageSwarm approves an open contract request whose filer holds ManageSwarm. A contract request of a filer that holds no ManageSwarm waits for an `approve` of the user, or of a node that holds ManageSwarm, on a node that holds ManageSwarm and did not file it, or for an `approve` with `as=user`. A node answers no request on its own once SwarmState holds a decline of it by this node or by the user.

When SwarmState holds the user's signature on the proposal of a join, the operation returns it and signs nothing. When it holds the chosen signer's answer to an app registration, a contract request, an expel request or an app request, the operation returns the entries it holds.

## Signers

An answer is signed with this node's key or with the user key. `as` names the key:

* Absent: each kind's own signer. The user key signs an `approve` of a join request, an expel request or an app request of level `user`. The node key signs an `approve` of an app registration, a contract request or an app request of level `manage_swarm`, and every `decline`.
* `node`: the node key. An `approve` of a join request, an expel request or an app request of level `user` is answered `no power`, and nothing is written: only the user key signs the Membership that answers a join request, an expulsion, and an answer that closes an app request of level `user`.
* `user`: the user key, which this node holds or reaches through a signer binding ([crypto, Signers](../../crypto/README.md#signers)). A Coldcard signs after the user presses the device. When this node cannot sign with the user key, the operation answers the key error, `no signing scheme available for key <user key>: ...`, and writes nothing.

Any other value is answered `invalid signer: want node or user`.

Three callers may choose the user key, explicitly or as the default of a join request, an expel request or an app request of level `user`:

* the user;
* this node's manager, for a query that originates on this node;
* a caller that may sign under the user key, because it holds [`mod.auth.sudo_action`](../../auth/types/mod.auth.sudo_action.md) for the user ([crypto](../../crypto/README.md)).

Any other caller is answered `no power`, and nothing is written. So a node, or a local program that calls as the node, never signs an answer with the user key, even when the node holds that key. A node that holds ManageSwarm holds the approve action of a join request or an expel request, and chooses the user key only as one of these three callers. The node key signs an answer of any caller that holds the approve action.

The signer must hold the power too, at the time of the call and when the answer is read: an approval and a contract the node key signs count only while auth allows this node the approve action, and those the user key signs count as the user's.

### The manager

This node's appointed [manager](../../sys/README.md#manager) holds the approve action of every request kind on this node, by appointment, for a query that originates on this node: not over a link, and not from an MCP agent. It holds no approve action through a contract, and passes none on. The manager signs no answer with its own key: its answer carries the node key or the user key, and it gets no power that its node and the user lack. It answers a join request, an expel request or an app request of level `user` with the user key, the default of those kinds, and an app registration, a contract request or an app request of level `manage_swarm` with the node key unless it names `as=user`. On a node that holds neither ManageSwarm nor the user key, its node-key approval of a contract request is answered `no power`, and its `as=user` answer the key error.

The manager also holds [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md) on this node, so it lists the requests with [`user.swarm_requests`](user.swarm_requests.md).

### A decline with the user key

A `decline` with `as=user` is a [`mod.user.signed_decline`](../types/mod.user.signed_decline.md) whose issuer is the user. It grants nothing and changes no status, like every decline. Every node that holds it ends its automatic answer to the request, as it does for its own decline: no node then approves the app registration or the contract request on its own. The user, or another caller, may still approve the request until its `Timeout`.

## Sequence

The diagram draws one call. A refusal writes nothing, and the operation answers it as [Returned objects](#returned-objects) lists it.

```text
Caller                    Node                              SwarmState
  |                         |                                 |
  |-- user.answer_request ->|                                 |
  |   id and answer         |                                 |
  |                         | waits until ready, answers one  |
  |                         | request at a time; refuses an   |
  |                         | unknown, expired or future      |
  |                         | request, a caller without the   |
  |                         | approve action of its kind, and |
  |                         | a signer the caller may not     |
  |                         | choose                          |
  |                         |-- adds its entries, in order -->|
  |<-- the first entry -----|                                 |
```

The entries the node adds depend on the answer and on the kind of the request, and the diagram below splits them by both. Its names drop the `mod.user.` prefix of [`mod.user.signed_decline`](../types/mod.user.signed_decline.md), [`mod.user.signed_approval`](../types/mod.user.signed_approval.md), [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md), [`mod.user.contract_signature`](../types/mod.user.contract_signature.md) and [`mod.user.signed_expulsion`](../types/mod.user.signed_expulsion.md), and the `mod.auth.` prefix of [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md):

```text
answer
  +-- decline --> signed_decline, by the node key, or the user key with as=user
  +-- approve, by the kind of the request
       +-- join request --> contract_signature by the user key on the
       |                    carrier's proposal; no approval; as=node: no power
       +-- expel request --> signed_expulsion by the user key that names
       |                     the request; no approval; as=node: no power
       +-- contract request
       |    +-- as=user --> signed_approval by the user key,
       |    |     signed_contract_proposal from the user to the filer,
       |    |     the user key's contract_signature on it
       |    +-- filed by another node --> signed_approval,
       |    |     signed_contract_proposal from this node to the filer,
       |    |     this node's contract_signature on it
       |    +-- filed by this node --> signed_approval, and
       |          signed_contract from this node to the app
       +-- app registration --> signed_approval, by the node key, or the
       |                        user key with as=user
       +-- app request, level user --> signed_approval by the user key;
       |                               as=node: no power
       +-- app request, level manage_swarm --> signed_approval, by the node
                                               key, or the user key with as=user
```

This node proposes every `signed_contract_proposal` with its node key, whoever signs its contract.

The entries reach the node that waits on the request, such as the carrier of a join or the filer of an expel request, by the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)). A decline does not end that wait. [User State, A request's life](../../../topics/user-state.md#a-requests-life) draws the status of the request, which no answer changes, and [Requests and answers](../README.md#requests-and-answers) states the rules.

## Arguments

* id (object_id.sha256, required) – The request's entry ID, as [`user.swarm_requests`](user.swarm_requests.md) streams it.
* answer (string8, required) – `approve` or `decline`.
* as (string8, optional) – `node` or `user`: the key that signs the answer. Absent, each kind's own signer: the user key for an `approve` of a join request, an expel request or an app request of level `user`, the node key otherwise ([Signers](#signers)).

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `invalid answer: want approve or decline` if `answer` is neither.
* An `error_message` reading `invalid signer: want node or user` if `as` is neither.
* An `error_message` reading `swarm state holds no request with this id` if `id` names no stored request.
* An `error_message` reading `request expired` if the request's `Timeout` has passed.
* An `error_message` reading `request filed in the future` if the request's `FiledAt` is later than the time of the call.
* An `error_message` reading `request kind not answerable` if the request is of a kind that has no answer action. The five kinds SwarmState stores have one each, so no stored request is answered this way.
* An `error_message` reading `no power` if auth does not allow the caller the answer action of the request's kind, for `approve` and for `decline`. The message also answers an `approve` that auth does not allow this node, for an app registration or a contract request, and a request this node filed that this node may not link. It carries the reason after a colon when this node holds no key of the identity the request names, and when an external authority, not a handler, allows the action and the request asks for a permit that no request may ask for. The handler itself refuses such a request with the bare `no power`. It also answers an `approve` of a join request, an expel request or an app request of level `user` with `as=node`, a caller that may not choose the user key, and a signer that auth does not allow the approve action.
* An `error_message` reading `no signing scheme available for key <user key>: ...` if the answer is signed with the user key and this node can sign with it neither itself nor through a signer binding.
* An `error_message` reading `the app is not hosted by the filer` if the request is an app request, the answer is `approve`, and SwarmState holds no hosted_app contract from the request's filer to its app.
* An `error_message` reading `identity expelled from swarm` if the request is a join request and the user has expelled its joiner or its carrier.
* An `error_message` reading `no proposal of the membership that answers the join request` if the request is a join request and SwarmState holds no proposal of its membership.
* An `error_message` reading `joiner has not signed its membership` if the request is a join request and the joiner has not signed the proposal.
* An `error_message` reading `node is already a swarm member` if the request is a join request, SwarmState holds no signature of the user on its proposal, and SwarmState holds a membership of the joiner that is in force.
* An `error_message` reading `no active contract` or `cannot expel the swarm user` if the request is an expel request and the node has no active contract, or the request's subject is the user.
* An `error_message` if signing fails or SwarmState refuses the answer.
* The answer, which SwarmState holds too: for `decline` a `mod.user.signed_decline`; for `approve` of an app registration, a contract request or an app request a `mod.user.signed_approval`; for `approve` of a join a `mod.user.contract_signature`; for `approve` of an expel request a `mod.user.signed_expulsion`.

A `mod.user.signed_approval` and a `mod.user.signed_decline` name the request's entry ID as `RequestID`. A `mod.user.contract_signature` names the proposal's entry ID as `ProposalID`. A `mod.user.signed_expulsion` names the expel request's entry ID as `RequestID`.

## Examples

Approving an app registration or a contract request:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Approving a join, as the user. The user key signs, the default for a join:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.contract_signature","Object":{"ProposalID":"data1...","Signer":"02c4...","Sig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

The manager approves a contract request with the user key, under its own token on this node. The approval's issuer is the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -as user -out json
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"02c4...","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Approving an expel request, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.signed_expulsion","Object":{"Expulsion":{"Issuer":"02c4...","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","ExpelledAt":"2026-12-09T10:00:00Z","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Declining with the node key:

```shellsession
$ astral-query user.answer_request -id data1... -answer decline -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Declining with the user key, which ends the automatic answer of every node:

```shellsession
$ astral-query user.answer_request -id data1... -answer decline -as user -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"02c4...","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

An `approve` of a join with `as=node` writes nothing:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -as node -out json
{"Type":"error_message","Object":"no power"}
```
