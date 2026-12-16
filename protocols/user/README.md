# user

The `user` protocol manages the identity of the user that owns this node, the
swarm of nodes operating under that user.

A node joins a user's swarm by holding a Membership: a
[`mod.auth.signed_contract`](../auth/types/mod.auth.signed_contract.md) that
carries the permit [`mod.user.member_action`](types/mod.user.member_action.md),
signed by its issuer, the user key or a manager node, and by its subject
([Memberships](#memberships)). The
swarm's members are the identities whose Membership holds in SwarmState
([SwarmState entries](#swarmstate-entries)). The same contract carries the
node's powers, one permit for each:
[ManageSwarm](types/mod.user.manage_swarm_action.md) and
[ManageUserData](types/mod.user.manage_user_data_action.md), which the user key
issues, and a manager node issues ManageUserData alone ([Powers](#powers)). Once
a node has an
active contract it can serve information about the user (`user.info`) and enumerate the swarm
(`user.swarm_status`, `user.list_siblings`). `user.contract` answers the active
contract to any caller that holds a direct link to the node.
[User State](../../topics/user-state.md) draws the states a node passes through
with respect to its user.

The user key signs every Membership except one that a manager node issues
([Memberships](#memberships)).
`user.bootstrap` claims a node without an
active contract in one call: it derives the user's key from BIP-39 words, signs
the node's Membership, with both powers, for both parties, activates
the Membership and issues an access token for the user. `user.derive_identity`
answers the user that words derive and changes nothing. `user.mnemonic` answers the words `user.bootstrap`
stored, to the user or the manager, for a later backup; `user.forget_mnemonic`
deletes them. [`user.join`](ops/user.join.md) makes a node without an active
contract ask to join through a member of the swarm, its carrier, with the powers
it asks for. The carrier
files the join request and a proposal of the Membership in SwarmState with
[`user.carry_join`](ops/user.carry_join.md), the joiner signs the proposal in
that session, and the issuer of the Membership, the user or the carrier, signs
them by approving the request with
[`user.answer_request`](ops/user.answer_request.md) ([Joins](#joins)).
[`user.adopt`](ops/user.adopt.md) starts the same join from the carrier: a member
asks a node without an active contract to join through it, with the powers the
caller names.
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
[`user.follow_swarm_state`](ops/user.follow_swarm_state.md), and a read of the
files of SwarmState ([SwarmState files](#swarmstate-files)).
The action carries an optional `EntryID`: nil asks for the whole swarm and set
for one entry. The follow op authorizes the whole swarm first, and each entry
only for a hosted app that is refused the whole swarm. A read of an entry's
file authorizes that entry, and a listing of the folders the whole swarm. A
member and the user ignore `EntryID` and see everything; an app sees the
requests and answers that concern it, and the contracts whose issuer or subject
it is ([apphost, App requests](../apphost/README.md#app-requests)).
`user.contract` asks for no action and answers every directly linked caller.
`mod.user.admin_swarm_action` covers [`user.expel`](ops/user.expel.md),
[`user.adopt`](ops/user.adopt.md) and
[`user.introduce`](ops/user.introduce.md).
[`user.answer_request`](ops/user.answer_request.md) asks for
[`mod.user.answer_request_action`](types/mod.user.answer_request_action.md) for
the caller and for the approve action of the request's kind for the signer
([Requests and answers](#requests-and-answers)). The
handler of each decides who holds it ([auth, Authority in a
swarm](../auth/README.md#authority-in-a-swarm)): the user holds
`mod.user.admin_swarm_action`, and passes it on only through a contract it
signs. Every swarm member holds `mod.user.see_swarm_action`. Expelling, acting as
the user (`mod.auth.sudo_action` with the user as `AsID`) need the user key or
a contract chain from the user key; no Membership and no power permit
grants either. No node relays as the user
([App Routing, Reach](../../topics/app-routing.md#reach)).

A node follows the SwarmState of every node it holds a link with, while the
node has a user and the linked node is not banned
([Synchronisation](#synchronisation)). It follows any linked node, not only the
members, since a node that has just claimed knows no member yet, and a linked
node that is not a member refuses the follow. Each new link to a node reopens
the follow over that link once the stream of the old one ends. Memberships,
contracts and expulsions reach the members through SwarmState alone: a node
pushes no contract to a member and accepts no pushed contract.

[`user.introduce`](ops/user.introduce.md) makes this node meet a member that no
member links yet. The two nodes exchange their memberships with
[`user.exchange_membership`](ops/user.exchange_membership.md): this node sends
its own, and the member answers its own. Each admits the other's by its
signatures and its anchor, as it admits every entry. Then each follows the
other as it follows every member. The exchange is a query this node makes, and
no push.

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

An expulsion voids the node it bans. It also voids each node that the banned
node admitted with a Membership it issued ([Joins](#joins)) and that no longer
counts as a member ([Memberships](#memberships)). A node that stores the
expulsion closes its links with every node it voids. A node pushes an expulsion
to every node it voids, since a voided node can no longer read SwarmState. The
node that signs an expulsion with [`user.expel`](ops/user.expel.md) pushes it to
the expelled node once, and dials the expelled node if it must. Every node
linked with a voided node when it stores the expulsion pushes it to that node
once too. That includes the node that signs an expulsion to approve an expel
request with [`user.answer_request`](ops/user.answer_request.md), which dials no
node it is not linked with. Each time a node gains a link to a voided node, it
pushes that node the expulsion that voids it and nothing else, and follows
nothing of it. A push that a voided node does not answer while it stays linked
repeats after a delay that starts at 1 second and doubles, up to 1 minute. The
members learn an expulsion from SwarmState. A node accepts a pushed expulsion
only when its user issued it and it names the node or the issuer of the node's
active contract. A node that stores an expulsion that voids it leaves the
swarm: it closes its links with the members and clears its active contract.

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
the subject's signature, subject identity match, remaining validity, and that it
is a Membership — so a stored value that fails validation never takes effect.
An active contract that is no Membership, such as a claim made with the former
`privileged` permit, is cleared when the node starts, and the node is claimed
again: no earlier claim carries over.

## SwarmState entries

[User State](../../topics/user-state.md#swarmstate-entries) draws the entries
below, how answers and results name a request, and a request's life.

The `user` protocol defines the entry types of SwarmState, the signed record of
who belongs to a user's swarm and what its members asked for and were given.
The `user` module keeps each node's copy, checks every entry before it stores
it, and syncs it ([Synchronisation](#synchronisation)).
[`user.swarm_requests`](ops/user.swarm_requests.md) lists the stored requests
with their status, and [`user.answer_request`](ops/user.answer_request.md)
answers one with an approval, the issuer's signature on a joiner's membership,
the user's expulsion, or a decline.

An entry is a signed object, stored as `swarmstate/<object type>/<object id>`:
one folder per kind, named by the entry's object type. These are the entries:

| Entry | Signed by |
|-------|-----------|
| [`mod.user.signed_contract_request`](types/mod.user.signed_contract_request.md) | the filing node |
| [`mod.user.signed_join_request`](types/mod.user.signed_join_request.md) | the carrier |
| [`mod.user.signed_expel_request`](types/mod.user.signed_expel_request.md) | the filing member |
| [`mod.apphost.signed_register_identity_request`](../apphost/types/mod.apphost.signed_register_identity_request.md) | the app's host |
| [`mod.apphost.signed_app_request`](../apphost/types/mod.apphost.signed_app_request.md) | the app, with the key its host minted |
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

[`user.answer_request`](ops/user.answer_request.md) answers only a query that
originates on this node, from this node, the swarm user or the node's manager
([`mod.user.answer_request_action`](types/mod.user.answer_request_action.md)).
Its argument `as` names the signer: `node`, the default, or `user`. The answer
carries the signer's signature, and the power that decides it is the signer's,
not the caller's.

An answer is a reaction to a request and gives no authority to anything. What a
request yields is a contract or an expulsion, and a contract's authority is its
own two signatures ([Two signatures](#two-signatures)).
[`user.answer_request`](ops/user.answer_request.md) approves a request by its
kind:

* An app registration request is approved with a `mod.user.signed_approval`.
  The host mints the app once an approval stands whose issuer may approve now
  ([`apphost.register`](../apphost/ops/apphost.register.md)).
* A contract request is approved with a `mod.user.signed_approval`, the
  `mod.user.signed_contract_proposal` of the contract from the approver to the
  filer, and the approver's signature on that contract. The approver is the
  node or the user. The filer signs it as subject ([App grants](#app-grants)).
* A join request is approved by the user, or by the carrier when it is a manager
  node, with the issuer's signature on the Membership that the carrier proposed,
  with the powers the request names. The carrier's proposal names the issuer, and
  the signer must be that issuer. It has no approval ([Joins](#joins)).
* An expel request is approved by the user alone, with a
  `mod.user.signed_expulsion` that names the request.
* An app request is answered by the user, or by a node that auth allows
  `mod.user.manage_swarm_action`, with a `mod.user.signed_approval` or a
  `mod.user.signed_decline` that the signer signs. The app reads its outcome from the answers it may
  see ([apphost, App requests](../apphost/README.md#app-requests)).
* Any request may be closed by a decline.

A decline is a trace and grants nothing: it ends the automatic answer of the node
that signs it, and a decline of the user ends the automatic answer of every
node. It does nothing else. It does not change the request's status and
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
(the joiner signs the proposal of its contract in
[`user.carry_join`](ops/user.carry_join.md), and the issuer signs it when it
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

* A Membership, a contract that carries the member permit, rests on the user key
  as its issuer, or on a manager node as its issuer ([Memberships](#memberships)).
  A Membership of a node issuer is rejected when it carries a permit other than
  the member permit and `mod.user.manage_user_data_action`, and it is not yet
  admitted until the set holds a Membership of its issuer that the user key
  issued and that carries `mod.user.manage_swarm_action`. A power permit has no
  rule of its own: a separate contract that carries one rests by the rule below
  ([Powers](#powers)).
* A contract with a `mod.apphost.hosted_app_action` permit is rejected when
  its subject is the user. Any other contract rests on its issuer or its
  subject, the user or a member.
* An expulsion rests on the user key as its issuer, and its subject is not the
  user.
* An app request rests on the app's registration contract: a
  `mod.apphost.hosted_app_action` contract that a member issued to its signer,
  the app ([`mod.apphost.app_request`](../apphost/types/mod.apphost.app_request.md#admission)).
* Any other request rests on its signer, the filer or the carrier of a join
  request, as a member. An approval or a decline rests on its signer, the user or a member.
  A proposal rests on its proposer, a member.
* A signature rests on its proposal, which the set must hold. Its signer is the
  issuer or the subject of the proposal's contract, and it verifies against that
  contract.

An entry that rests on one the set lacks is refused as not yet, and the node adds
it again once the set grows. An entry whose own bytes fail is rejected, and the
node does not fetch it again until it restarts: it keeps the IDs it rejected in
memory.

### Memberships

A Membership is a [`mod.auth.contract`](../auth/types/mod.auth.contract.md) by
which the user, or a manager node, admits the subject to the swarm. There is no
separate membership wire type: SwarmState stores a Membership as a `mod.auth.signed_contract` in
`contracts`.

A contract is a Membership when it carries the permit
[`mod.user.member_action`](types/mod.user.member_action.md). It may carry power
permits beside it ([Powers](#powers)). Reading a contract as a Membership checks
neither its shape, its signatures, its expiry nor the user's expels.

A new Membership carries that permit, one permit for each power, and an expiry. Its `RequestID` names the
join request it answers, or is `null` when the user key signs it directly, as in
the claim. Each node stores the swarm user at its claim, and its user is that
stored identity, not the issuer of its Membership. The permit puts the word
`member` in the contract's signable text, so a Coldcard shows it, for example:

```
<issuer> grants <subject> member depth 0 until 2027-11-25 10:00:00
```

The member permit makes its subject part of the swarm and gives it nothing
more: connectivity with the swarm's nodes
([`mod.nodes.connect_action`](../nodes/types/mod.nodes.connect_action.md)) and
reading and syncing SwarmState as itself
([`mod.user.see_swarm_action`](types/mod.user.see_swarm_action.md)). It reads no
objects. Every power beyond that is a power permit ([Powers](#powers)).

**Who issues.** The user key issues a Membership, and so does a manager node: a
node whose Membership from the user carries ManageSwarm. The issuer is the
proposal's: the carrier picks it when it proposes ([Joins](#joins)). A node
issues a Membership with no power or with ManageUserData alone, and it cannot
pass on ManageSwarm, which the user issues with a `Delegation` of 0.
SwarmState admits a Membership of no other issuer ([Admission](#admission)). A
member that is no manager node issues none.

A node-issued Membership counts for a reader only while the Membership of its
issuer that the user key issued is in force, the issuer has the ManageSwarm
permit in it, and the user has not expelled the issuer. Expelling the issuer
ends the Memberships it issued. Such a Membership has the default expiry, with
no cap from its issuer's Membership. The set counts the subject as a member
once it holds that Membership and the issuer's Membership from the user.

A node holds one Membership at a time as far as the swarm is concerned, though
it may have stored several, for example after joining again. The view reads the
one that expires last.

### Powers

A power is a permit that a Membership carries beside the member permit. There
are two:

| Power | Permit | Word | Gives |
|-------|--------|------|-------|
| ManageSwarm | [`mod.user.manage_swarm_action`](types/mod.user.manage_swarm_action.md) | `manage_swarm` | Administering the node's network, reading node state, reading and changing every VFS, discovering every service, using blueprints, reading the swarm through a contract it signs, reading objects, approving app registrations and contract requests |
| ManageUserData | [`mod.user.manage_user_data_action`](types/mod.user.manage_user_data_action.md) | `manage_user_data` | Reading objects as itself |

The power actions are auth actions, and the auth walk checks the powers. The
handler of each is not node-local and allows the user alone. A node holds the
power when a contract from the user to it carries the permit, so the walk
reaches the user's handler through that contract. For ManageUserData, a second
clause answers for the issuer of a contract: it allows an issuer that holds
ManageSwarm, so a contract that a manager node issues passes the power on to its
subject. The walk's veto refuses an expelled node at every level. Whether a
holder passes an action on through a contract it signs depends on the handler of that action, as for every action
([auth, Authority in a swarm](../auth/README.md#authority-in-a-swarm)). Neither
power grants a power of the user: swarm administration, approving an expel
request, acting as the user and relaying as the user stay with the user alone. A
ManageSwarm holder approves a join with its own key only in the scope of
[Joins](#joins).

* **Shape.** One contract from the user to the node carries the member permit
  and one permit for each power, with one expiry. A `Delegation` of 0 and no
  constraints are a convention: no code enforces it, and the user does not pass
  a delegable power. Its `RequestID` names the join request it answers, or is
  `null` in the claim.
* **Who issues.** The user key issues every power. ManageSwarm is not delegable:
  no node issues it, and a holder passes it on through no contract. A manager
  node issues ManageUserData, in the Membership it issues to a node it admits
  ([Memberships](#memberships)). Any contract that a ManageSwarm holder issues
  passes ManageUserData on to its subject.
* **Where the powers are chosen.** The claim issues one Membership with
  ManageSwarm and ManageUserData to the node it claims, also when it restores a
  node from the user's words. [`user.join`](ops/user.join.md) and
  [`user.adopt`](ops/user.adopt.md) take `powers`, one comma list; the join
  request carries it ([`mod.user.join_request`](types/mod.user.join_request.md))
  and the Membership carries one permit for each power in it. A Membership
  with no power permit holds the member permit alone. A request for
  `manage_swarm` needs the user as issuer ([Joins](#joins)).
* **Promotion.** The user may later sign a separate contract from the user to a
  member node that carries a power permit. No operation issues it. The auth walk
  grants the power from any contract from the user that carries the permit, and
  SwarmState admits that contract by the generic rule, as it admits any contract
  that rests on its issuer or its subject ([Admission](#admission)).
* **Read.** A node holds a power when the auth walk allows the action to it: a
  contract from the user to it that is in force carries the permit, or, for
  ManageUserData, a contract from a ManageSwarm holder does, and the user has not
  expelled it.
* **End.** A power ends with the contract that carries it, at its expiry, or
  when its subject is expelled or stops being a member.

The tiers `member`, `trusted` and `privileged` are gone, and with them the
`Tier` type, the tier permits `mod.user.trusted_action` and
`mod.user.privileged_action`, the `tier` argument and `JoinRequest.Tier`. A
former `member` tier contract carries the member permit, so it is a Membership.
A `trusted` or `privileged` tier contract is no Membership and the node clears
it at start. Each former tier maps to a Membership:

| Former tier | Now |
|-------------|-----|
| `member` | a Membership |
| `trusted` | a Membership with ManageUserData |
| `privileged` | a Membership with ManageSwarm and ManageUserData |

Every rule that asked for a tier asks for a permit now: a rule for Privileged
asks for ManageSwarm, one for Trusted asks for ManageUserData, and one for a
member asks for a Membership. A tier chosen at join time is a power chosen at
join time. Under the tiers `privileged` included `trusted`: the two powers are
independent now, and the claim gives both. To make a node privileged as before,
ask for both powers.

### App grants

An app's permits come from the swarm through the app's host. The grant is two
contracts, each with both signatures:

```
host files ContractRequest{FiledBy: host, Identity: app, Permits: Q}
approver answers: Approval; proposal of Contract{Issuer: approver, Subject: host,
                  Q with Delegation 1, RequestID}; its IssuerSig on that contract
host signs the proposal as subject                                approver -> host
host signs Contract{Issuer: host, Subject: app, Q at Delegation 0}; both keys are on the host
auth walks: app -> host -> approver -> handler or external authority
```

* **Who approves.** The signer of
  [`user.answer_request`](ops/user.answer_request.md) approves a contract
  request, under
  [`mod.user.approve_contract_request_action`](types/mod.user.approve_contract_request_action.md).
  Auth allows it to the user, to every node that holds ManageSwarm, and to an
  identity that holds it through a contract chain from either, for a request of a
  member that the signer did not file and whose permits a request may ask for
  ([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md)). The
  approver is the issuer of the contract, so auth must allow it the action. With
  `as=node` the approver is the approving node. With `as=user` it is the user:
  the approving node proposes the contract with its key, the issuer is the user,
  and the user key signs it as issuer. The filer's own node never approves its
  request with its own key: it answers with `as=user`.
* **Delegation.** The approver's contract to the host holds every permit of the
  request, each with a `Delegation` of 1 (`apphost.request_contract` files every
  permit with `Delegation` 0), so that the host may pass it on to the app. The
  host's contract to the app carries the same permits with `Delegation` 0.
* **The host is in every chain.** The contract from the approver expires 3650
  days after the request's `FiledAt` at the latest, and no later than the
  approver's own Membership when the approver is a node. The user's contract has
  no cap from the proposing node's Membership. The expiry nests: the app's contract ends no later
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
proposes the Membership, the joiner signs first, and the issuer decides. The
joiner asks for powers (`powers` of [`user.join`](ops/user.join.md)), none
when it asks for its Membership alone.

The carrier picks the issuer when it proposes, because the joiner signs the
body before anyone approves it. A carrier that holds ManageSwarm proposes a
join with itself as the issuer when the request asks for no power or for
`manage_user_data` alone. Any other request, a request for `manage_swarm`
included, and any other carrier, has the user as the issuer. The user issues
ManageSwarm with a `Delegation` of 0, so a node cannot pass it on.

1. The carrier sends its own membership. When a manager node issued it, the
   carrier sends first the Membership of that issuer from the user, which
   carries ManageSwarm. The user of the swarm is the issuer of the membership
   sent first. The carrier files in SwarmState a join request for the joiner
   with the powers the joiner asked for, and a proposal of the joiner's
   Membership: one contract from the issuer to the joiner that carries the
   member permit and one permit for each power it asked for.
2. The joiner checks that the issuer is the user it joins or the carrier, the
   subject is this node and the `RequestID` is the request the carrier sent. It
   checks no permit. It signs the contract as subject and sends the signature
   back. The carrier adds it to SwarmState.
3. The issuer approves the join request with
   [`user.answer_request`](ops/user.answer_request.md). A user-issued proposal
   is approved with `as` set to `user`, on a node that can sign with the user
   key. A node-issued proposal is approved with `as` set to `node` on the
   carrier, and the user cannot approve it. The answer is the issuer's signature
   on the same contract.
   Before the joiner's signature on it is in the set, the answer is `joiner has not signed its membership`.
4. With both signatures in the set, every node that holds them assembles the
   contract. The carrier sends the Membership to the joiner, which holds it as
   its active contract.

The diagram draws one join. The numbers name the steps above, and the dotted
arrows are the pull of SwarmState ([Synchronisation](#synchronisation)). The
user's approval is drawn in the lane of the node that holds the user key; a
carrier that issues the Membership approves in its own lane.

```text
Caller           Joiner               Carrier              User key holder
  |                |                     |                     |
  |-- user.join -->|                     |                     |
  |                |-- user.carry_join ->|                     |
  |                |                     | files or reuses the |
  |                |                     | request and the     |
  |                |                     | proposals (1)       |
  |                |<-- its membership --|                     |
  |                |<-- join request ----|                     |
  |                |<-- proposals -------|                     |
  |                |-- signatures (2) -->|                     |
  |                |                     | adds them           |
  |                |<-- each answer -----|                     |
  |                |                     |.. sync ............>|
  |                |                     |                     | the user:
  |                |                     |                     | answer_request
  |                |                     |                     | approve; the
  |                |                     |                     | user key
  |                |                     |                     | signs (3)
  |                |                     |<.. sync ............|
  |                |                     | assembles the       |
  |                |                     | contracts (4)       |
  |                |<-- membership, eos -|                     |
  |                | claims it           |                     |
  |<-- membership -|                     |                     |
```

The carrier files the request and the proposal before it sends its own
membership, so they stay in SwarmState when the joiner then refuses the join.
When SwarmState already holds a Membership of the joiner in force, the carrier
files nothing: it sends that Membership right after its own, then `eos`. When
the request's `Timeout` passes before the membership exists, the carrier
answers `request expired`. The diagram leaves out the route that
[`user.join`](ops/user.join.md) looks for before it calls the carrier, and a
joiner that leaves before the end, which re-attaches to the same request when it
calls again.

The Membership expires 365 days after the request's
`FiledAt`, not after the time of signing. A joiner that calls again after a
dropped connection re-attaches to the same open request and receives the same
Membership body.

* The carrier checks no power of the joiner and signs no contract, unless it is
  the issuer: the issuer's answer decides what the joiner receives. The issuer
  signs only the contracts that the request fixes: the Membership, with a power
  permit for each of the request's powers.
* The carrier refuses a joiner the user has expelled, and a joiner that the
  auth index counts as a member while SwarmState holds no membership of it in
  force. It files at most 4 open join requests for one joiner and 64 in all,
  and answers `too many open join requests` beyond that.
* The `RequestID` of the Membership is the join request's entry ID. The Membership fulfils the request. A
  request that its issuer does not answer within its hour expires, and the joiner
  calls again to file a new one.

A member starts the same join with [`user.adopt`](ops/user.adopt.md). The member
asks a node without an active contract to run [`user.join`](ops/user.join.md)
through it, as an invitation, with the powers the caller of `user.adopt` names.
The node admits the query only over a link from the carrier it names, only while
it holds no active contract, and not in nearby mode Silent. The four steps above
follow, with the member as the carrier. When the caller of `user.adopt` is the
user, the member answers the request in the same call as the issuer of its
proposal: with its own key when it issued the proposal, which is the user's
approval, else with the user key when it can sign with it. On a member that
holds the ManageSwarm permit, the member itself and its
[manager](../sys/README.md#manager) may call `user.adopt` too. Their call answers the request only when the member issued the
proposal, with the member's own key, and never with the user key. Every other
call leaves the request open until the issuer answers it with
`user.answer_request`. Any other adopter needs `mod.user.admin_swarm_action` over the node, which the user holds and
passes on only through a contract it signs. The adoption adds no entry type to
SwarmState: the node signs the proposal and the issuer signs the approval.

### Synchronisation

Each node's copy of SwarmState lives in the node's own [VFS](../vfs/README.md),
owned by the node identity, under `/swarmstate/<object type>/<object id>`. A
merge is a union: nothing is overwritten or deleted. The node checks every entry
from every route before it stores it, and every stored entry again when it
starts: an entry that fails, or a file outside the folder of its entry's object
type, is left out of the copy and never streamed by
[`user.follow_swarm_state`](ops/user.follow_swarm_state.md). Its file stays, and
a reader that reads it does not admit it.

A node pulls, and nothing is pushed. Two operations serve the copy:

* [`user.follow_swarm_state`](ops/user.follow_swarm_state.md) streams a
  [`mod.user.swarm_state_ref`](types/mod.user.swarm_state_ref.md) for each
  stored entry, and with `follow` the ref of each entry stored later;
* [`vfs.read`](../vfs/ops/vfs.read.md) answers the file the ref's path names
  ([SwarmState files](#swarmstate-files)).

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
  |<-- a ref {ID, Kind} per entry, then eos --------|
  |<-- the ref of each entry it adds later ---------|
  | skips the IDs it holds, IDs it rejected         |
  | since it started, and entries over 64 KiB       |
  |-- vfs.read /swarmstate/<Kind>/<ID>, one ------->|
  |                                                 | checks see_swarm
  |<-- the file's bytes ----------------------------|
  | checks the bytes' ObjectID is the ID            |
  | adds the entry:                                 |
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
`user.follow_swarm_state`, `follow` set to `true`, and reads each entry it lacks
with `vfs.read` of the file the ref names, one entry per query. It admits an
entry only when the ObjectID of the bytes it read is the ID of the ref, and
skips an entry the peer does not serve. It reads no entry larger than 64 KiB,
the largest the store admits. A follow that ends while
the node stays linked reopens after a delay that starts at 1 second and doubles
up to 1 minute. It does not reopen after a refusal by a node that is not a
member, or when the copy is full. Every 30 seconds, plus up to 10 % of that, the
node indexes the files of its copy that were written without its store.

### SwarmState files

The node is the [evaluator](../vfs/README.md#the-nodes-own-vfs) of its own VFS,
and the user module answers it for `/swarmstate`. A caller that the rules of the
VFS refuse is allowed:

* a listing of `/swarmstate` and of `/swarmstate/<kind>` by
  `mod.user.see_swarm_action` for the whole swarm, so a member lists them and an
  app does not;
* a read of `/swarmstate/<kind>/<id>` by `mod.user.see_swarm_action` with
  `EntryID` set to `<id>`, so a member reads every entry file and a hosted app
  the entry files it may see.

A file whose ObjectID is not the `<id>` in its name is refused, and so is every
other path of the node's VFS and every write. The rule reads the file as it is
and does not ask whether the set admitted it: a member may read a file under
`/swarmstate` that did not come through the store, and its reader does not admit
it. An expelled node and a node that is no member are refused.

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
