# user.answer_request

Answer a request stored in SwarmState with an approval or a decline, add the answer to SwarmState, and return it. `approve` signs the answer that fits the kind of the request. `decline` signs a [`mod.user.signed_decline`](../types/mod.user.signed_decline.md) with this node's key, for a request of any kind. The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`.

The operation waits until this node has loaded SwarmState, then looks up the request. It answers `swarm state holds no request with this id` when `id` names no stored request. It answers `request expired` when the request's `Timeout` has passed at the time of the call, whatever its status, and `request filed in the future` when the request's `FiledAt` is later than the time of the call, whatever its kind. An answer does not change the request's status ([`user.swarm_requests`](user.swarm_requests.md)). Answers run one at a time, so two calls for one request return the same answer.

Both answers need an action that auth allows the caller: the approve action of the request's kind, for `decline` as for `approve`. A caller that auth does not allow it is answered `no power`, and the operation signs and writes nothing. The action decides who may decline because this node's decline ends the automatic answer of this node to the request. The operation returns this node's decline of the request when SwarmState holds one, and signs a new one otherwise.

An `approve` answers by the kind of the request:

* An app registration request, `mod.apphost.signed_register_identity_request`: the action is `mod.apphost.approve_app_registration_action`. The answer is a [`mod.user.signed_approval`](../types/mod.user.signed_approval.md) that this node signs. Auth allows the action to the user, to every node that holds [ManageSwarm](../types/mod.user.manage_swarm_action.md), and to an identity that holds it through a contract chain from either. It allows the action to this node alone, for a request this node filed, while the `register_self_approve` setting of the `apphost` module is on. The setting is off by default. The operation checks this node's own power too, since an approval is checked against its issuer when it is read. A caller that may approve, on a node that may not, is answered `no power`.
* An app request, `mod.apphost.signed_app_request`: the action is `mod.user.manage_swarm_action`. Auth allows it to the user, and to every node that holds [ManageSwarm](../types/mod.user.manage_swarm_action.md). The answer is a [`mod.user.signed_approval`](../types/mod.user.signed_approval.md) that this node signs. The operation checks this node's own power too, since apps see an approval only when its issuer may manage the swarm. A caller that may approve, on a node that may not, is answered `no power`. The request is never fulfilled: the app reads its outcome from the answers it may see ([apphost, App requests](../../apphost/README.md#app-requests)).
* A join request, `mod.user.signed_join_request`: the action is `mod.user.approve_join_action`. Auth allows it to the user, and to an identity that holds it through a contract the user signs. The answer is the user's signature on the Membership that answers the request, with the permits of the request's `Powers`, a `mod.user.contract_signature`. The user key signs the contract of the proposal that the request's carrier filed ([`user.carry_join`](user.carry_join.md)), and nothing else: the Membership, whose issuer, joiner, permits and expiry are the ones the request fixes. A Coldcard signs after the user presses the device. With the joiner's signature on the same proposal, the user's signature completes the contract. Every node that holds both signatures assembles the `mod.auth.signed_contract`. A join request has no `mod.user.signed_approval`. The operation signs nothing for a joiner whose Membership in force SwarmState holds, unless SwarmState already holds the user's signature on the proposal, because a join never changes the powers of a node whose Membership is in force. A joiner whose memberships have all expired may join again. SwarmState never admits a join request whose carrier is its joiner ([`mod.user.join_request`](../types/mod.user.join_request.md)), so the operation answers `swarm state holds no request with this id` for one.
* A contract request, `mod.user.signed_contract_request`: the action is `mod.user.approve_contract_request_action`. Auth allows it to the user, to every node that holds ManageSwarm, and to an identity that holds it through a contract chain from either, when all of these hold:
  * The caller did not file the request.
  * The filer holds an active membership.
  * Each permit of the request is one that a request may ask for ([`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md)), and the caller or this node may issue its action, as the issuer of a contract link.

  The operation checks this node's own power too: auth must allow this node the action. A node that auth does not allow the action, such as a node that holds no ManageSwarm contract and no contract naming the action, answers `no power`, whoever calls. The answer is three entries, added in this order: a `mod.user.signed_approval` that this node signs, the [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md) of the contract from this node to the filer, and this node's `mod.user.contract_signature` on that contract as its issuer. The contract holds every permit of the request, each with a `Delegation` of 1, and names the request as its `RequestID`. It expires 3650 days after the request's `FiledAt` at the latest, and no later than this node's Membership. The operation returns the approval. The filer signs the contract as its subject once the entries reach it.

  The filer's own node answers a request it filed in another way, when it holds ManageSwarm and may issue each permit of the request. The answer is a `mod.user.signed_approval` and a `mod.auth.signed_contract` from this node directly to the identity the request names, each permit with a `Delegation` of 0, signed by this node as both parties. A node that holds no key of that identity answers `no power`. The action refuses the filer as the caller, so the automatic answer of this node never approves its own request. The user's answer does.
* An expel request, `mod.user.signed_expel_request`: the action is `mod.user.approve_expel_action`. Auth allows it to the user, and to an identity that holds it through a contract the user signs. The answer is the `mod.user.signed_expulsion` that the user key signs for the request's subject, naming the request as its `RequestID`. It writes no approval. A key that a signer holds signs after the user presses the device. The expulsion bans the subject as [`user.expel`](user.expel.md) does. Every node linked with the subject pushes it there when it stores it, and this node dials no subject it is not linked with.

A node also answers some requests on its own, as itself, by the same rules and without this operation. It approves an open app registration when auth allows this node to approve it. A node that holds ManageSwarm approves an open contract request whose filer holds ManageSwarm. A contract request of a filer without ManageSwarm waits for the user's `approve` on a ManageSwarm holder that did not file it.

When SwarmState holds the user's signature on the proposal of a join's Membership, the operation returns it and signs nothing. When it holds this node's answer to a contract request or an expel request, the operation returns the entries it holds.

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
  |                         | request, and a caller without   |
  |                         | the approve action of its kind  |
  |                         |-- adds its entries, in order -->|
  |<-- the first entry -----|                                 |
```

The entries the node adds depend on the answer and on the kind of the request, and the diagram below splits them by both. Its names drop the `mod.user.` prefix of [`mod.user.signed_decline`](../types/mod.user.signed_decline.md), [`mod.user.signed_approval`](../types/mod.user.signed_approval.md), [`mod.user.signed_contract_proposal`](../types/mod.user.signed_contract_proposal.md), [`mod.user.contract_signature`](../types/mod.user.contract_signature.md) and [`mod.user.signed_expulsion`](../types/mod.user.signed_expulsion.md), and the `mod.auth.` prefix of [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md):

```text
answer
  +-- decline --> signed_decline, by this node's key
  +-- approve, by the kind of the request
       +-- join request --> contract_signature by the user key on the
       |                    carrier's proposal; no approval
       +-- expel request --> signed_expulsion by the user key that names
       |                     the request; no approval
       +-- contract request
       |    +-- filed by another node --> signed_approval,
       |    |     signed_contract_proposal from this node to the filer,
       |    |     this node's contract_signature on it
       |    +-- filed by this node --> signed_approval, and
       |          signed_contract from this node to the app
       +-- app registration or app request --> signed_approval
```

The entries reach the node that waits on the request, such as the carrier of a join or the filer of an expel request, by the pull of SwarmState ([user, Synchronisation](../README.md#synchronisation)). A decline does not end that wait. [User State, A request's life](../../../topics/user-state.md#a-requests-life) draws the status of the request, which no answer changes, and [Requests and answers](../README.md#requests-and-answers) states the rules.

## Arguments

* id (object_id.sha256, required) – The request's entry ID, as [`user.swarm_requests`](user.swarm_requests.md) streams it.
* answer (string8, required) – `approve` or `decline`.

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `invalid answer: want approve or decline` if `answer` is neither.
* An `error_message` reading `swarm state holds no request with this id` if `id` names no stored request.
* An `error_message` reading `request expired` if the request's `Timeout` has passed.
* An `error_message` reading `request filed in the future` if the request's `FiledAt` is later than the time of the call.
* An `error_message` reading `request kind not answerable` if the request is of a kind that has no answer action. The five kinds SwarmState stores have one each, so no stored request is answered this way.
* An `error_message` reading `no power` if auth does not allow the caller the answer action of the request's kind, for `approve` and for `decline`. The message also answers an `approve` that auth does not allow this node, for an app registration, a contract request or an app request, and a request this node filed that this node may not link. It carries the reason after a colon when this node holds no key of the identity the request names, and when an external authority, not a handler, allows the action and the request asks for a permit that no request may ask for. The handler itself refuses such a request with the bare `no power`.
* An `error_message` reading `identity expelled from swarm` if the request is a join request and the user has expelled its joiner or its carrier.
* An `error_message` reading `no proposal of the membership that answers the join request` if the request is a join request and SwarmState holds no proposal of its Membership.
* An `error_message` reading `joiner has not signed its membership` if the request is a join request and the joiner has not signed the proposal of its Membership.
* An `error_message` reading `node is already a swarm member` if the request is a join request, SwarmState holds no signature of the user on its proposal, and SwarmState holds a membership of the joiner that is in force.
* An `error_message` reading `no active contract` or `cannot expel the swarm user` if the request is an expel request and the node has no active contract, or the request's subject is the user.
* An `error_message` if signing fails or SwarmState refuses the answer.
* The answer, which SwarmState holds too: for `decline` a `mod.user.signed_decline`; for `approve` of an app registration, a contract request or an app request a `mod.user.signed_approval`; for `approve` of a join the `mod.user.contract_signature` on the Membership; for `approve` of an expel request a `mod.user.signed_expulsion`.

A `mod.user.signed_approval` and a `mod.user.signed_decline` name the request's entry ID as `RequestID`. A `mod.user.contract_signature` names the proposal's entry ID as `ProposalID`. A `mod.user.signed_expulsion` names the expel request's entry ID as `RequestID`.

## Examples

Approving an app registration, a contract request or an app request:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Approving a join, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.contract_signature","Object":{"ProposalID":"data1...","Signer":"02c4...","Sig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

Approving an expel request, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.signed_expulsion","Object":{"Expulsion":{"Issuer":"02c4...","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","ExpelledAt":"2026-12-09T10:00:00Z","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Declining:

```shellsession
$ astral-query user.answer_request -id data1... -answer decline -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```
