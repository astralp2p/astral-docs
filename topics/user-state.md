# User State

A [`Node`](../core-definitions/node.md) belongs to at most one
[`User`](../core-definitions/user.md), and the nodes of one user form that
user's [`Swarm`](../core-definitions/swarm.md). This page draws that relation
three ways: the states a node passes through with respect to its user, the
entries of SwarmState and how they name the requests, and the life of one
request. [User and Swarm](user-and-swarm.md) explains the user and the swarm in
plain words, and [Node Setup, Three states](node-setup.md#three-states) the
three states that [`user.info`](../protocols/user/ops/user.info.md) reports.

## A node and its user

The diagram takes the three states of Node Setup and splits `claimed` by the
node's membership: in force, or past its expiry. Each arrow names the operation
or the event that moves the node.

```text
               appoint a manager
    fresh  ──────────────────────►  unclaimed  ◄──────────────────┐
      │                                 │                         │
      │ user.adopt                      │ user.bootstrap,         │
      │                                 │ user.join or            │
      │                                 │ user.adopt              │
      └────────────────┬────────────────┘                         │
                       ▼                                          │
               claimed, in force ─────────────────────────────────┤
               Membership, and the        the user's expulsion    │
               powers it holds            of it, or of a node in  │
                                          its chain, reaches it   │
                       │                                          │
                       │ the membership's expiry passes           │
                       ▼                                          │
               claimed, expired ──────────────────────────────────┘
                                          the expulsion reaches it,
                                          or the node restarts
```

* A node's Membership makes it a member and gives it nothing more.
  [`user.bootstrap`](../protocols/user/ops/user.bootstrap.md) claims the node
  with a Membership and both management contracts, ManageSwarm and
  ManageUserData, and [`user.join`](../protocols/user/ops/user.join.md) or
  [`user.adopt`](../protocols/user/ops/user.adopt.md) gives it a Membership
  alone. The user issues that Membership, or the adopting node does, with its
  node key, when it holds ManageSwarm and the node itself or its manager called
  `user.adopt`; only the node, its manager and the user may call it. A node that is a member already gets no new request from
  [`user.carry_join`](../protocols/user/ops/user.carry_join.md): it holds one
  Membership in force at a time. A node whose Membership expired joins again,
  after a restart.
  [user, Management contracts](../protocols/user/README.md#management-contracts)
  lists what each management contract gives, and how it ends.
* Under the default gate, `user.bootstrap` and `user.join` run on an
  `unclaimed` node only. The invitation of `user.adopt` arrives over a link,
  which the gate does not judge, so it claims a `fresh` node too.
* An expired membership stays the node's active contract until the node
  restarts, so `user.info` still reads `claimed`. The auth index no longer
  counts it, so the node is no member and holds no management power, on itself
  and on every peer. At the next start the node clears the expired contract.
* An expulsion that another node signs reaches the expelled node only in a
  push: every node that holds the ban refuses the node's follow and reads of
  SwarmState. The node that signs the ban with `user.expel` pushes it, and
  dials the expelled node if it must. Every node linked with the expelled node
  when it stores the ban pushes it too. That includes the node that signs an
  approved expel request, which dials no node it is not linked with. Every node
  that holds the ban pushes it again on each new link with the expelled node,
  until the expelled node answers it. The expelled node accepts the push, closes
  its links with the members and clears its active contract
  ([`user.expel`](../protocols/user/ops/user.expel.md#sequence)). It applies the
  ban its own copy holds again at each start.
* A Membership that a node issued counts only while every link of its chain
  counts ([user, Memberships](../protocols/user/README.md#memberships)). When the
  user expels a node above it in its chain, the node is voided: no member
  counts it and it holds no power, while `user.info` on it still reads
  `claimed`. Every member that stores the expulsion closes its links with the
  voided node and pushes the expulsion to it when they were linked. The voided
  node accepts it, closes its links with the members and clears its active
  contract, as an expelled node does. It is not banned, and may join again.
* A node that signs with the user key can sign its own ban: with `user.expel`,
  which does not refuse the node's own identity, or by approving an expel
  request that names it. It then adds the ban itself and leaves the swarm in
  the same way.
* Every join path refuses an expelled node: the carrier, the adopter, the
  user's approval, the adopter's own signature as issuer and the joiner's own
  check of the carrier's chain. No
  operation lifts a ban, and the user is never expelled.
* A node never goes back to `fresh`: it records that it was owned.

## SwarmState entries

SwarmState holds five kinds of request and the entries that answer them. Each
arrow points from an entry to the entry it names, and its label is the field
that names it. A result names the request with two fields: its `RequestID`,
and its party, which is the request's subject: the result's `Subject`, or
for an app registration its `Issuer` and for an app request its `Host`, the
host that filed the request.

```text
      ┌────────────────────────────────────────────────────────────┐
      │ request: a contract, join, expel, app registration or app  │
      │ request, signed by its filer                               │
      └────────────────────────────────────────────────────────────┘
              ▲                     ▲                     ▲
    RequestID │  Contract.RequestID │                     │ RequestID, party
              │                     │                     │
    ┌─────────┴──────────┐  ┌───────┴────────┐    ┌───────┴──────────┐
    │ approval or        │  │ proposal of a  │    │ result: a        │
    │ decline            │  │ contract       │    │ contract, an     │
    └────────────────────┘  └───────┬────────┘    │ expulsion or an  │
                                    ▲             │ app result       │
                         ProposalID │             └──────────────────┘
                            ┌───────┴────────┐
                            │ signature of a │
                            │ party          │
                            └────────────────┘
```

* **Requests.** A
  [`mod.user.signed_contract_request`](../protocols/user/types/mod.user.signed_contract_request.md)
  is filed by an app's host, for the identity it names; a
  [`mod.user.signed_join_request`](../protocols/user/types/mod.user.signed_join_request.md)
  by the carrier, for the joiner; a
  [`mod.user.signed_expel_request`](../protocols/user/types/mod.user.signed_expel_request.md)
  by a member, for the node to expel; a
  [`mod.apphost.signed_register_identity_request`](../protocols/apphost/types/mod.apphost.signed_register_identity_request.md)
  by an app's host, for itself; and a
  [`mod.apphost.signed_custom_request`](../protocols/apphost/types/mod.apphost.signed_custom_request.md)
  by an app's host, for the app. Each carries one signature, its filer's, and a
  `Timeout` at most 1 hour after its `FiledAt`. SwarmState admits it once its
  filer is a member.
* **Answers.**
  [`mod.user.signed_approval`](../protocols/user/types/mod.user.signed_approval.md)
  and [`mod.user.signed_decline`](../protocols/user/types/mod.user.signed_decline.md)
  name the request in `RequestID`. An approval answers an app registration, a
  contract request or an app request only; a decline answers any kind. A
  [`mod.user.signed_contract_proposal`](../protocols/user/types/mod.user.signed_contract_proposal.md)
  puts up a contract whose `RequestID` names the request, and a
  [`mod.user.contract_signature`](../protocols/user/types/mod.user.contract_signature.md)
  carries one party's signature on that contract and names the proposal in
  `ProposalID`. No answer ends the request or changes its status; the host of
  an app request ends it with a result once it acts on an answer.
* **Results.** A
  [`mod.auth.signed_contract`](../protocols/auth/types/mod.auth.signed_contract.md)
  that names the request in `RequestID` and has the request's subject as
  `Subject` ends a join request or a contract request: the joiner's membership
  or the contract to the identity a contract request names. One that names the
  request and has its filer as `Issuer` ends an app registration request: the
  host's hosted_app contract to the app. Every node that holds
  the proposal of a membership and both signatures on it assembles the
  membership
  ([user, Two signatures](../protocols/user/README.md#two-signatures)).
  A
  [`mod.user.signed_expulsion`](../protocols/user/types/mod.user.signed_expulsion.md)
  that names the request ends an expel request. `user.expel` signs an
  expulsion with no `RequestID`, which ends no request. A
  [`mod.apphost.signed_custom_request_result`](../protocols/apphost/types/mod.apphost.signed_custom_request_result.md)
  that names the request and has its filer as `Host` ends an app request,
  approved or declined.
* **IDs.** Every reference holds the entry ID of the signed form as stored,
  signatures included, not the ID of the unsigned body
  ([user, SwarmState entries](../protocols/user/README.md#swarmstate-entries)).

## A request's life

A request's status is derived from SwarmState when it is read, and never
stored ([`mod.user.request_status`](../protocols/user/types/mod.user.request_status.md)).

```text
            the filer adds the signed request
                        │
                        ▼
                  ┌──────────┐     a result enters          ┌───────────┐
  an answer ────► │   open   │ ───────────────────────────► │ fulfilled │
  (no change)     └──────────┘                              └───────────┘
                        │                                         ▲
                        │ the Timeout passes                      │
                        ▼                                         │
                  ┌──────────┐     a result enters                │
  an answer ────► │ expired  │ ───────────────────────────────────┘
  (no change)     └──────────┘
```

* A result wins: a request whose result SwarmState holds is `fulfilled`,
  whatever its `Timeout`. The assembly of a contract reads no clock, so a
  result can still enter after the `Timeout`, for example a membership
  assembled from signatures given before it.
* After the `Timeout`,
  [`user.answer_request`](../protocols/user/ops/user.answer_request.md) refuses
  the request with `request expired`, and no node answers it on its own, with
  one exception. The filer of a contract request signs, as the subject, a
  proposal that reaches it after the `Timeout`, and every node that holds both
  signatures assembles the approver's contract to the filer. The host links its
  app only before the `Timeout`, so that contract fulfils the request only when
  the request names the filer itself. A request for an app stays `expired`, and
  the app asks again.
* Nothing leaves the set. An expired request stays, and counts toward no cap
  on open requests, so a new call files a new request.
* [`user.carry_join`](../protocols/user/ops/user.carry_join.md),
  [`user.file_expel_request`](../protocols/user/ops/user.file_expel_request.md)
  and
  [`apphost.request_contract`](../protocols/apphost/ops/apphost.request_contract.md)
  wait for the result while their caller stays connected, and answer
  `request expired` at the `Timeout`. No answer ends the wait, a decline
  included.
  [`apphost.request_approval`](../protocols/apphost/ops/apphost.request_approval.md)
  waits the same way, and ends with its host's result, which a decline that the
  host acts on writes too
  ([apphost, App requests](../protocols/apphost/README.md#app-requests)).

## Where each flow is drawn

* [user, Joins](../protocols/user/README.md#joins) – a join through a carrier,
  from the caller of `user.join` to the node that signs with the user key.
* [`user.adopt`](../protocols/user/ops/user.adopt.md#sequence) – the same join,
  started by the carrier.
* [`user.introduce`](../protocols/user/ops/user.introduce.md#sequence) – two
  members that meet through an exchange of their Memberships.
* [`user.answer_request`](../protocols/user/ops/user.answer_request.md#sequence)
  – one answer, and the entries it adds by the kind of the request.
* [`user.expel`](../protocols/user/ops/user.expel.md#sequence) – the ban, the
  push to the expelled node and the sync to the members.
* [`user.file_expel_request`](../protocols/user/ops/user.file_expel_request.md#sequence)
  – a member's request that the user expel a node.
* [user, Synchronisation](../protocols/user/README.md#synchronisation) – the
  pull of SwarmState from one linked peer.
