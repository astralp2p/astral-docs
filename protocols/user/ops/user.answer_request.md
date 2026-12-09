# user.answer_request

Answer a request stored in SwarmState with an approval or a decline, add the answer to SwarmState, and return it. `approve` signs the answer that fits the kind of the request. `decline` signs a [`mod.user.signed_decline`](../types/mod.user.signed_decline.md) with this node's key, for a request of any kind. The operation answers only a query that did not arrive over a link: a query of origin `network` is answered `origin not allowed: network`.

The operation looks up the request next. It answers `swarm state holds no request with this id` when `id` names no stored request, and `request expired` when the request's `Timeout` has passed at the time of the call, whatever its status. An answer does not change the request's status ([`user.swarm_requests`](user.swarm_requests.md)).

A `decline` needs no action. The operation returns this node's decline of the request when SwarmState holds one, and signs a new one otherwise.

An `approve` needs an action that auth allows the caller, and the answer depends on the kind of the request:

* An app registration request, `mod.user.signed_apphost_register_identity_request`: the action is `mod.user.approve_app_registration_action`. The answer is a [`mod.user.signed_approval`](../types/mod.user.signed_approval.md) that this node signs. Auth allows the action to the user, to every `privileged_member` node, and to an identity that holds it through a contract chain from either. It allows the action to this node alone, for a request this node filed, while the `register_self_approve` setting of the `apphost` module is on. The setting is off by default. The operation checks this node's own power too, since an approval is checked against its issuer when it is read. A caller that may approve, on a node that may not, is answered `no power`.
* A join request, `mod.user.signed_join_request`: the action is `mod.user.approve_join_action`. Auth allows it to the user, and to an identity that holds it through a contract the user signs. The answer is the user's signature on the membership that answers the request, a `mod.user.contract_signature`. The user key signs the contract of the proposal that the request's carrier filed ([`user.carry_join`](user.carry_join.md)), and nothing else: its issuer, joiner, tier and expiry are the ones the request fixes. A Coldcard signs after the user presses the device. With the joiner's signature on the same proposal, the user's signature completes the membership. Every node that holds both signatures assembles the `mod.auth.signed_contract`. A join request has no `mod.user.signed_approval`.
* A request of any other kind, a contract request or an expel request: an `approve` is answered `request kind not answerable`.

When SwarmState holds the user's signature on the proposal of a join, the operation returns it and signs nothing.

## Arguments

* id (object_id.sha256, required) – The request's entry ID, as [`user.swarm_requests`](user.swarm_requests.md) streams it.
* answer (string8, required) – `approve` or `decline`.

## Returned objects

The operation returns one of:
* An `error_message` reading `origin not allowed: network` if the query arrived over a link.
* An `error_message` reading `invalid answer: want approve or decline` if `answer` is neither.
* An `error_message` reading `swarm state holds no request with this id` if `id` names no stored request.
* An `error_message` reading `request expired` if the request's `Timeout` has passed.
* An `error_message` reading `request kind not answerable` if the answer is `approve` and the request is of a kind other than an app registration or a join.
* An `error_message` reading `no power` if the answer is `approve` and auth does not allow the caller to approve the request, or does not allow this node to, for an app registration.
* An `error_message` reading `request filed in the future` if the request is a join request and its `FiledAt` is later than the time of the call.
* An `error_message` reading `identity expelled from swarm` if the request is a join request and the user has expelled its joiner or its carrier.
* An `error_message` reading `no proposal of the membership that answers the join request` if the request is a join request and SwarmState holds no proposal of its membership.
* An `error_message` reading `joiner has not signed its membership` if the request is a join request and the joiner has not signed the proposal.
* An `error_message` if signing fails or SwarmState refuses the answer.
* The answer, which SwarmState holds too: for `decline` a `mod.user.signed_decline`; for `approve` of an app registration a `mod.user.signed_approval`; for `approve` of a join a `mod.user.contract_signature`.

A `mod.user.signed_approval` and a `mod.user.signed_decline` name the request's entry ID as `RequestID`. A `mod.user.contract_signature` names the proposal's entry ID as `ProposalID`.

## Examples

Approving an app registration:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Approving a join, as the user:

```shellsession
$ astral-query user.answer_request -id data1... -answer approve -out json
{"Type":"mod.user.contract_signature","Object":{"ProposalID":"data1...","Signer":"02c4...","Sig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

Declining:

```shellsession
$ astral-query user.answer_request -id data1... -answer decline -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```
