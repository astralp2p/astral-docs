# user

The `user` protocol manages the identity of the user that owns this node, the
swarm of nodes operating under that user.

A node joins a user's swarm by holding a membership: a
[`mod.auth.signed_contract`](../auth/types/mod.auth.signed_contract.md) with one
tier permit (`member`, `trusted` or `privileged`), signed by the user key
and by its subject ([SwarmState entries](#swarmstate-entries)). The swarm's
members are the identities whose membership holds there. Once a node has an active contract
it can serve information about the user (`user.info`) and enumerate the swarm
(`user.swarm_status`, `user.list_siblings`). `user.contract` answers the active
contract to any caller that holds a direct link to the node.
[User State](../../topics/user-state.md) draws the states a node passes through
with respect to its user.

The user key signs every membership. `user.bootstrap` claims a node without an
active contract in one call: it derives the user's key from BIP-39 words, signs
the node's privileged membership for both parties, activates it and issues an
access token for the user. `user.derive_identity` answers the user that words
derive and changes nothing. `user.mnemonic` answers the words `user.bootstrap`
stored, to the user or the manager, for a later backup; `user.forget_mnemonic`
deletes them. [`user.join`](ops/user.join.md) makes a node without an active
contract ask to join through a member of the swarm, its carrier. The carrier
files the join request and a proposal of the membership in SwarmState with
[`user.carry_join`](ops/user.carry_join.md), the joiner signs the proposal in
that session, and the user signs it by approving the request with
[`user.answer_request`](ops/user.answer_request.md) ([Joins](#joins)).
[`user.adopt`](ops/user.adopt.md) starts the same join from the carrier: a member
asks a node without an active contract to join through it.
[`user.introduce`](ops/user.introduce.md) makes two members meet: this node
links to the named node and the two synchronise SwarmState in both directions,
with no contract pushed. Only the user expels: `user.expel` needs
`mod.user.admin_swarm_action`, signs the ban with the user key and adds it to
SwarmState; the list of bans is inspectable via `user.list_expelled`. Banned
nodes hold a `mod.user.signed_expulsion`. A node asks for a ban with
[`user.file_expel_request`](ops/user.file_expel_request.md), which files an
expel request that the user approves with
[`user.answer_request`](ops/user.answer_request.md).

The user module applies no admission policy. A join, an app's registration, the
permits of an app and a ban are requests in SwarmState that the user, or a node
that auth allows, answers ([Requests and answers](#requests-and-answers)).

A node emits a
[`mod.user.swarm_member_joined`](types/mod.user.swarm_member_joined.md) or
[`mod.user.swarm_member_left`](types/mod.user.swarm_member_left.md) event for
each node that enters or leaves its local swarm member set.

The module reads no setting from `user.yaml`. A `user.yaml` that sets a removed
key, `reconcile_interval`, `sibling_sync_interval`, `sibling_sync_disabled` or
`policies`, is refused, and the node does not start.

`mod.user.see_swarm_action` covers every read except `user.contract`,
[`user.mnemonic`](ops/user.mnemonic.md) and
[`user.derive_identity`](ops/user.derive_identity.md) —
`user.info`, `user.list_siblings`, `user.swarm_status`, `user.list_expelled`,
[`user.swarm_requests`](ops/user.swarm_requests.md),
[`user.follow_swarm_state`](ops/user.follow_swarm_state.md) and
[`user.read_swarm_state_entry`](ops/user.read_swarm_state_entry.md).
`user.contract` asks for no action and answers every directly linked caller.
`mod.user.admin_swarm_action` covers [`user.expel`](ops/user.expel.md),
[`user.adopt`](ops/user.adopt.md) and
[`user.introduce`](ops/user.introduce.md).
[`user.answer_request`](ops/user.answer_request.md) asks for the approve action
of the request's kind ([Requests and answers](#requests-and-answers)). The
handler of each decides who holds it ([auth, Authority in a
swarm](../auth/README.md#authority-in-a-swarm)): the user holds
`mod.user.admin_swarm_action`, and passes it on only through a contract it
signs. Every swarm member holds `mod.user.see_swarm_action`. Expelling, acting as
the user (`mod.auth.sudo_action` with the user as `AsID`) and relaying as the
user (`mod.nodes.relay_for_action` with the user as `ForID`) need the user key or
a contract chain from the user key; no membership grants any of them.

A node follows the SwarmState of every node it holds a link with, while the
node has a user and the linked node is not banned
([Synchronisation](#synchronisation)). It follows any linked node, not only the
members, since a node that has just claimed knows no member yet, and a linked
node that is not a member refuses the follow. Each new link to a node reopens
the follow over that link once the stream of the old one ends. Memberships,
contracts and expulsions reach the members through SwarmState alone: a node
pushes no contract to a member and accepts no pushed contract.

[`user.introduce`](ops/user.introduce.md) makes this node meet a member that no
member links yet. This node reads the member's SwarmState with
`user.follow_swarm_state`, `membership` set to `true`, and presents its own
membership first in that read, as [`user.carry_join`](ops/user.carry_join.md)
sends the carrier's first. The member admits it by its signatures and its
anchor, the user key, as it admits every entry, and then serves the read. The
member then follows this node as it follows every member. The presented
membership is part of a read, and no push.

When the local swarm gains a member, the node pulls the member's endpoints, and
pulls its alias with `user.info`, as itself. The member refuses `user.info`
until it holds this node's membership, which reaches it by its own follow of
this node, so the node pulls the alias again after a delay that starts at 1
second and doubles, up to 5 pulls.

A node wakes its link to a member of its local swarm when a
[`mod.nodes.endpoints_updated_event`](../nodes/types/mod.nodes.endpoints_updated_event.md)
names the member: a node that is not linked to the member dials at once instead
of waiting out the link's backoff of up to 15 minutes
([Endpoint exchange in the local swarm](../nodes/README.md#endpoint-exchange-in-the-local-swarm)).

A node pushes an expulsion to the node it bans, since the expelled node can no
longer read SwarmState. The node that signs an expulsion with
[`user.expel`](ops/user.expel.md) pushes it to the expelled node once, and dials
the expelled node if it must. Every node linked with the expelled node when it
stores the expulsion pushes it once too. That includes the node that signs an
expulsion to approve an expel request with
[`user.answer_request`](ops/user.answer_request.md), which dials no node it is
not linked with. Each time a node gains a link to a node its user has expelled,
it pushes that node its own expulsion alone and follows nothing of it. The
members learn an expulsion from SwarmState. A node accepts a pushed expulsion
only when it names the node and its user issued it, and then leaves the swarm:
it closes its links with the members and clears its active contract.

A node refuses links with a node its user has expelled once the expelled node
has answered a push of its own expulsion from this node, by accepting it or by
rejecting it ([Link admission](../nodes/README.md#link-admission)). Until that
answer the node admits the expelled node's links, so the expelled node can
receive its expulsion over them. When the answer arrives, the node closes its
links with the expelled node, and it neither dials the expelled node nor
accepts its connections again. The node keeps the answers in memory only: after
a restart it admits the expelled node until the expelled node answers again. A
node without an active contract refuses no node. On the node that issues the
expulsion, the answer ends the direct push of the expulsion to the expelled
node, so that push completes before the node closes its links with it.

A node acts on a [`mod.nearby.peer_seen`](../nearby/types/mod.nearby.peer_seen.md)
only when it names the node's own user. It links at once to a peer that is a
member of its local swarm and is not linked, instead of waiting out the link's
backoff of up to 15 minutes. It ignores every other peer: a node of its user
that is no member enters the swarm through a join ([Joins](#joins)), and the
node reads no contract of a peer and pushes none of its own. Unowned nodes and
nodes of other users are listed by `nearby`, never contacted.

The active contract is validated on every application — the issuer's signature,
the subject's signature, subject identity match, remaining validity, and one
tier permit — so a stored value that fails validation never takes effect.

## SwarmState entries

[User State](../../topics/user-state.md#swarmstate-entries) draws the entries
below, how answers and results name a request, and a request's life.

The `user` protocol defines the entry types of SwarmState, the signed record of
who belongs to a user's swarm and what its members asked for and were given.
The `user` module keeps each node's copy, checks every entry before it stores
it, and syncs it ([Synchronisation](#synchronisation)).
[`user.swarm_requests`](ops/user.swarm_requests.md) lists the stored requests
with their status, and [`user.answer_request`](ops/user.answer_request.md)
answers one with an approval, the user's signature on a joiner's membership, the
user's expulsion, or a decline.

An entry is a signed object, stored as `swarmstate/<object type>/<object id>`:
one folder per kind, named by the entry's object type. These are the entries:

| Entry | Signed by |
|-------|-----------|
| [`mod.user.signed_contract_request`](types/mod.user.signed_contract_request.md) | the filing node |
| [`mod.user.signed_join_request`](types/mod.user.signed_join_request.md) | the carrier |
| [`mod.user.signed_expel_request`](types/mod.user.signed_expel_request.md) | the filing member |
| [`mod.apphost.signed_register_identity_request`](../apphost/types/mod.apphost.signed_register_identity_request.md) | the app's host |
| [`mod.user.signed_approval`](types/mod.user.signed_approval.md) | the answering member or the user key |
| [`mod.user.signed_decline`](types/mod.user.signed_decline.md) | the answering member or the user key |
| [`mod.user.signed_contract_proposal`](types/mod.user.signed_contract_proposal.md) | the proposing member |
| [`mod.user.contract_signature`](types/mod.user.contract_signature.md) | none of its own: it carries the issuer's or the subject's signature on the proposal's contract |
| [`mod.auth.signed_contract`](../auth/types/mod.auth.signed_contract.md) | issuer and subject |
| [`mod.user.signed_expulsion`](types/mod.user.signed_expulsion.md) | the user key |

An entry's ID is the object ID of the signed form exactly as stored, signatures
included. Every reference holds that ID: an answer's `RequestID`, a contract's
`RequestID` and a signature's `ProposalID`. It differs from the ID of the
unsigned body, which the signatures commit to.

Each signed body's signable text is one printable ASCII line of at most 217
bytes, so with the signer's 23-byte commitment it is at most 240 bytes and a
Coldcard can sign it ([coldcard](../coldcard/README.md)). A contract's text keeps that bound
whatever the contract holds: it names each action by a short word and ends its
list in a count of the actions it has no room to name
([`mod.auth.contract`](../auth/types/mod.auth.contract.md)).

### Requests and answers

A request stays answerable for at most 1 hour: its `Timeout` is after its
`FiledAt` and at most 1 hour after it, and a new request defaults to exactly 1
hour. Its status is a [`mod.user.request_status`](types/mod.user.request_status.md),
derived from the stored entries and never stored. SwarmState admits an answer of
the user or of any member. Whether the answerer may give it is checked when the
answer is read, under the approve action of the request's kind, as
[`mod.user.approval`](types/mod.user.approval.md) lists.

An answer is a reaction to a request and gives no authority to anything. What a
request yields is a contract or an expulsion, and a contract's authority is its
own two signatures ([Two signatures](#two-signatures)).
[`user.answer_request`](ops/user.answer_request.md) approves a request by its
kind:

* An app registration request is approved with a `mod.user.signed_approval`.
  The host mints the app once an approval stands whose issuer may approve now
  ([`apphost.register`](../apphost/ops/apphost.register.md)).
* A contract request is approved with a `mod.user.signed_approval`, the
  `mod.user.signed_contract_proposal` of the contract from the approving node to
  the filer, and the approving node's signature on that contract. The filer
  signs it as subject ([App grants](#app-grants)).
* A join request is approved by the user alone, with the user's signature on
  the membership that the carrier proposed. It has no approval
  ([Joins](#joins)).
* An expel request is approved by the user alone, with a
  `mod.user.signed_expulsion` that names the request.
* Any request may be closed by a decline.

A decline is a trace and grants nothing: it ends the automatic answer of the node
that signs it, and nothing else. It does not change the request's status and
does not end a `user.join` or an `apphost.request_contract` that waits for the
request's result. It takes nothing back: a contract that both parties already
signed keeps its authority, and a signed expulsion stays. A contract is taken
back only by expelling a party in its chain, or when it expires. The swarm
cannot revoke a single contract, and an app contract lasts up to 3650 days, so a
grant given in error lasts until its host is expelled or it expires.

A request is `fulfilled` once SwarmState holds its result, the entry that names
it as its `RequestID` ([`mod.user.request_status`](types/mod.user.request_status.md)).
A request that is `fulfilled` stays so whatever the answers that follow.

### Two signatures

A contract carries authority only when both its issuer and its subject signed
it. A contract with a missing or invalid signature grants nothing, wherever it
is held. SwarmState holds the signatures of a contract's parties apart from it:
a [`mod.user.signed_contract_proposal`](types/mod.user.signed_contract_proposal.md)
puts the contract up, and each party adds a
[`mod.user.contract_signature`](types/mod.user.contract_signature.md) on its
contract. Once the set holds a signature of each party, every node that holds
them assembles the `mod.auth.signed_contract`. Of the signatures a party has
stored, the node takes the one with the lowest entry ID, so every node builds the
same contract. Every producer of a contract collects both signatures: a join
(the joiner signs the proposal of its membership in
[`user.carry_join`](ops/user.carry_join.md), and the user key signs it when it
approves), an app's contract (the host signs as subject), and `user.bootstrap`.

The authority of a contract is walked from the actor through issuers to the
handler or the external authority that allows the action
([auth, Authority in a swarm](../auth/README.md#authority-in-a-swarm)).
A contract's `RequestID` only links it to the request it answers. It never adds
authority, and it never redirects the walk to the node that answered the
request.

### Admission

SwarmState admits an entry once it rests on the user or on a member. It checks
the entry's own bytes and signatures, and reads neither the clock, the
expulsions nor who may answer: readers decide the power of an entry, so every
node keeps the same set whatever order the entries arrive in.

* A membership rests on the user key as its issuer. A contract with a
  `mod.nodes.relay_for_action` permit rests on its subject, the app's host, as a
  member. Any other contract rests on its issuer or its subject, the user or a
  member.
* An expulsion rests on the user key as its issuer, and its subject is not the
  user.
* A request rests on its signer, the filer or the carrier of a join request, as
  a member. An approval or a decline rests on its signer, the user or a member.
  A proposal rests on its proposer, a member.
* A signature rests on its proposal, which the set must hold. Its signer is the
  issuer or the subject of the proposal's contract, and it verifies against that
  contract.

An entry that rests on one the set lacks is refused as not yet, and the node adds
it again once the set grows. An entry whose own bytes fail is rejected, and the
node does not fetch it again until it restarts: it keeps the IDs it rejected in
memory.

### Memberships

A membership is a [`mod.auth.contract`](../auth/types/mod.auth.contract.md) by
which the user admits the subject at a [tier](types/mod.user.tier.md). There
is no separate membership wire type: SwarmState stores a membership as a
`mod.auth.signed_contract` in `contracts`.

A contract is a membership when it carries exactly one tier permit, one of
[`mod.user.member_action`](types/mod.user.member_action.md),
[`mod.user.trusted_action`](types/mod.user.trusted_action.md) and
[`mod.user.privileged_action`](types/mod.user.privileged_action.md);
that permit names its tier. A contract with no tier permit, or with more than
one, is not a membership. Reading a contract as a membership checks neither its
signatures, its expiry nor the user's expels.

A new membership carries that one tier permit, with no constraints and no
delegation, and an expiry. Its `RequestID` names the join request it answers,
or is `null` when the user key signs it directly. A membership holds only when
that tier permit is its only permit, with no constraints and no delegation: a
membership with any other permit grants nothing, not even its tier. The permit
puts the tier in the contract's signable text, so a Coldcard shows it, for
example:

```
<issuer> grants <subject> privileged depth 0 until 2027-11-25 10:00:00
```

**Who issues.** Only the user adds nodes: the user key issues every membership,
whatever its tier, and SwarmState admits no membership of another issuer. A
member of any tier issues none.

A node holds one membership at a time as far as the swarm is concerned, though
it may have stored several, for example after joining again. The view reads the
membership of the highest tier, and among those the one that expires last. A
tier is fixed when a node joins: there is no promotion.

### App grants

An app's permits come from the swarm through the app's host. The grant is two
contracts, each with both signatures, except on the filer's own node (below):

```
host files ContractRequest{FiledBy: host, Identity: app, Permits: Q}
approver answers: Approval; proposal of Contract{Issuer: approver, Subject: host,
                  Q with Delegation 1, RequestID}; its IssuerSig on that contract
host signs the proposal as subject                                approver -> host
host signs Contract{Issuer: host, Subject: app, Q at Delegation 0}; both keys are on the host
auth walks: app -> host -> approver -> handler or external authority
```

* **Who approves.** A node approves a contract request with
  [`user.answer_request`](ops/user.answer_request.md), under
  [`mod.user.approve_contract_request_action`](types/mod.user.approve_contract_request_action.md).
  Auth allows it to the user, to every `privileged` node, and to an
  identity that holds it through a contract chain from either, for a request of a
  member that the caller did not file and whose permits a request may ask for
  ([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md)). The
  approving node is the issuer of the contract, so auth must allow it the action
  too.
* **One contract on the filer's node.** When the user approves the request on
  the node that filed it, and that node is Privileged, the grant is one
  contract: the host's to the app, each permit at `Delegation` 0, which the host
  signs as both parties. No approver's contract exists, and the host heads the
  chain ([`user.answer_request`](ops/user.answer_request.md)).
* **Delegation.** The approver's contract to the host holds every permit of the
  request, each with a `Delegation` of 1 (`apphost.request_contract` files every
  permit with `Delegation` 0), so that the host may pass it on to the app. The
  host's contract to the app carries the same permits with `Delegation` 0.
* **The host is in every chain.** The contract from the approver expires 3650
  days after the request's `FiledAt` at the latest, and no later than the
  approver's own membership. The expiry nests: the app's contract ends no later
  than the host's, and the host's no later than the approver's. Expelling the
  host, or the end of its membership, ends the app's grant as well. A grant
  issued straight from the approver to the app would leave the host out of the
  chain, and an expelled host would keep its apps' grants while it holds their
  keys; the protocol does not allow that.
* **Travel.** The approver's entries reach the host as every entry does: the
  host follows SwarmState, and the host is a member. An entry that arrives
  before its request is refused as not yet and added again later.
* **The host signs only what it asked for.** The host signs as subject only a
  proposal that answers a contract request it filed, whose subject is the filer
  or the identity the request names, and whose permits are all actions the
  request asks for. It signs the contract to its app once the contract from the
  approver exists and auth allows that approver to approve the request.
* **Residual risk.** The host's contract from the approver carries each
  permit with `Delegation` 1, one more than the `Delegation` 0 that
  `apphost.request_contract` files. The delegation limits how far a grant
  passes on, not whom it passes to. The host may sign the permits to any
  identity, including one outside the swarm, and need not publish that contract
  to SwarmState: a node's auth indexes a contract it receives from anywhere. A
  permit's constraints cannot narrow this, because an action evaluates them
  without knowing the contract it was reached through. The host already holds
  the app's key and acts as the app with these permits. What the protocol adds is
  that the host can pass them to identities that act without it, until the host
  is expelled or its contract expires. A swarm accepts this when it approves a
  request.
* **User powers do not pass through an app grant.** The host issues the app's
  contract, so the chain carries none of the four user powers
  ([auth, Authority in a swarm](../auth/README.md#authority-in-a-swarm)), even
  when the user key approved the request. An app that needs one of them holds a
  contract the user key issues to the app itself. This protocol defines no
  operation that requests such a contract.

### Joins

A joiner is not a member and cannot read SwarmState, so the proposal of its
membership cannot travel to it through the set. It signs while it is connected
to its carrier, a member of the swarm:
[`user.carry_join`](ops/user.carry_join.md) runs in one session. The carrier
proposes the membership, the joiner signs first, and the user decides.

1. The carrier sends its own membership, which names the user. It files in
   SwarmState a join request for the joiner at the tier the joiner asked for,
   and a proposal of the joiner's membership: a contract from the user to the
   joiner that carries the permit of that tier alone.
2. The joiner checks that the proposal is its membership at the tier it asked
   for, signs the contract as subject, and sends the signature back. The carrier
   adds it to SwarmState.
3. The user approves the join request with
   [`user.answer_request`](ops/user.answer_request.md) on a node that can sign
   with the user key. The answer is the user's signature on the same contract.
   Before the joiner's signature is in the set, the answer is `joiner has not
   signed its membership`.
4. With both signatures in the set, every node that holds them assembles the
   membership. The carrier sends it to the joiner, which holds it as its active
   contract.

The diagram draws one join. The numbers name the steps above, and the dotted
arrows are the pull of SwarmState ([Synchronisation](#synchronisation)). The
user's approval is drawn in the lane of the node that holds the user key.

```text
Caller           Joiner               Carrier              User key holder
  |                |                     |                     |
  |-- user.join -->|                     |                     |
  |                |-- user.carry_join ->|                     |
  |                |                     | files or reuses the |
  |                |                     | request and the     |
  |                |                     | proposal (1)        |
  |                |<-- its membership --|                     |
  |                |<-- join request ----|                     |
  |                |<-- proposal --------|                     |
  |                |-- signature (2) --->|                     |
  |                |                     | adds it             |
  |                |<-- each answer -----|                     |
  |                |                     |.. sync ............>|
  |                |                     |                     | the user:
  |                |                     |                     | answer_request
  |                |                     |                     | approve; the
  |                |                     |                     | user key
  |                |                     |                     | signs (3)
  |                |                     |<.. sync ............|
  |                |                     | assembles the       |
  |                |                     | membership (4)      |
  |                |<-- membership, eos -|                     |
  |                | claims it           |                     |
  |<-- membership -|                     |                     |
```

The carrier files the request and the proposal before it sends its own
membership, so both stay in SwarmState when the joiner then refuses the join.
When SwarmState already holds a membership of the joiner in force, the carrier
files nothing: it sends that membership right after its own, then `eos`. When
the request's `Timeout` passes before the membership exists, the carrier
answers `request expired`. The diagram leaves out the route that
[`user.join`](ops/user.join.md) looks for before it calls the carrier, and a
joiner that leaves before the end, which re-attaches to the same request when it
calls again.

The membership expires 365 days after the request's `FiledAt`, not after the
time of signing. A joiner that calls again after a dropped connection
re-attaches to the same open request and receives the same membership body.

* The carrier checks no tier and signs no membership: the user's answer decides
  what the joiner receives.
* The carrier refuses a joiner the user has expelled, and a joiner that the
  auth index counts as a member while SwarmState holds no membership of it in
  force. It files at most 4 open join requests for one joiner and 64 in all,
  and answers `too many open join requests` beyond that.
* The membership's `RequestID` is the join request's entry ID. A request that
  the user does not answer within its hour expires, and the joiner calls again to
  file a new one.

A member starts the same join with [`user.adopt`](ops/user.adopt.md). The member
asks a node without an active contract to run [`user.join`](ops/user.join.md)
through it, as an invitation: the node admits the query only over a link from
the carrier it names, only while it holds no active contract, and not in nearby
mode Silent. The four steps above
follow, with the member as the carrier. When the caller of `user.adopt` is the
user and the member can sign with the user key, the member answers the request
in the same call, which is the user's approval. Any other caller leaves the
request open until the user answers it with `user.answer_request`. The adopter
needs `mod.user.admin_swarm_action` over the node, which the user holds and
passes on only through a contract it signs. The adoption adds no entry type to
SwarmState: the node signs the proposal and the user signs the approval.

### Synchronisation

Each node's copy of SwarmState lives in the node's own [VFS](../vfs/README.md),
owned by the node identity, under `swarmstate/<object type>/<object id>`. A merge
is a union: nothing is overwritten or deleted. The node checks every entry from
every route before it stores it, and every stored entry again when it starts: an
entry that fails, or a file outside the folder of its entry's object type, is
left out of the copy and never served.

A node pulls, and nothing is pushed. Two operations serve the copy:

* [`user.follow_swarm_state`](ops/user.follow_swarm_state.md) streams the IDs
  of the stored entries, and with `follow` the IDs of the entries stored later;
* [`user.read_swarm_state_entry`](ops/user.read_swarm_state_entry.md) answers
  the stored entries among the IDs it receives.

The diagram draws one follow: a node, the follower, pulls the SwarmState of one
linked peer.

```text
Follower                                             Peer
  |                                                 |
  | on a new link, a member joined, a claim         |
  | or user.introduce:                              |
  |-- user.follow_swarm_state follow=true --------->|
  |                                                 | waits until ready,
  |                                                 | checks see_swarm
  |<-- its entry IDs, in order, then eos -----------|
  |<-- the ID of each entry it adds later ----------|
  | skips the IDs it holds, IDs it rejected         |
  | since it started, and entries over 64 KiB       |
  |-- user.read_swarm_state_entry, up to 64 IDs --->|
  |<-- the stored entries among them ---------------|
  | adds each entry:                                |
  |   accepted: stored, its hooks run               |
  |   not yet: held, added again as the             |
  |            set grows                            |
  |   rejected: not fetched again until             |
  |             the node restarts                   |
  |                                                 |
  | the stream ends, the peer still linked:         |
  | reopen after 1 s, doubling up to 1 min          |
```

Both serve the holders of `mod.user.see_swarm_action`: the user, this node and
every member of the swarm. A node follows each linked node with
`user.follow_swarm_state`, `follow` set to `true`, and reads the entries it
lacks with `user.read_swarm_state_entry`, at most 64 in one read. It reads no
entry larger than 64 KiB, the largest the store admits. A follow that ends while
the node stays linked reopens after a delay that starts at 1 second and doubles
up to 1 minute. It does not reopen after a refusal by a node that is not a
member, or when the copy is full. Every 30 seconds, plus up to 10 % of that, the
node indexes the files of its copy that were written without its store.

### Events

The module emits no event for an entry of SwarmState. The only events it emits,
as a `mod.events.event` to the node's own receivers
([events](../events/README.md)), are
[`mod.user.swarm_member_joined`](types/mod.user.swarm_member_joined.md) and
[`mod.user.swarm_member_left`](types/mod.user.swarm_member_left.md), one for
each node that enters or leaves the local swarm member set. A receiver reads
the stored entries with the operations of [Synchronisation](#synchronisation).
[`mod.user.swarm_node_banned`](types/mod.user.swarm_node_banned.md) is defined,
and the module does not emit it.
