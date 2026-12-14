# user

The `user` protocol manages the identity of the user that owns this node, the
swarm of nodes operating under that user.

A node joins a user's swarm by holding a Membership: a
[`mod.auth.signed_contract`](../auth/types/mod.auth.signed_contract.md) that
carries the one permit
[`mod.user.member_action`](types/mod.user.member_action.md), signed by its
issuer, the user key or a node that holds ManageSwarm, and by its subject
([Memberships](#memberships)). The swarm's members are
the identities whose Membership holds in SwarmState
([SwarmState entries](#swarmstate-entries)). Powers beyond membership are
contracts of their own, the management contracts ManageSwarm and
ManageUserData, which a member gets and loses without touching its Membership
([Management contracts](#management-contracts)). Once a node has an active contract
it can serve information about the user (`user.info`) and enumerate the swarm
(`user.swarm_status`, `user.list_siblings`). `user.contract` answers the active
contract to any caller that holds a direct link to the node.
[User State](../../topics/user-state.md) draws the states a node passes through
with respect to its user.

The user key signs the Memberships the user issues. `user.bootstrap` claims a node without an
active contract in one call: it derives the user's key from BIP-39 words, signs
the node's Membership and both management contracts for both parties,
activates the Membership and issues an access token for the user. `user.derive_identity` answers the user that words
derive and changes nothing. `user.mnemonic` answers the words `user.bootstrap`
stored, to the user or the manager, for a later backup; `user.forget_mnemonic`
deletes them. [`user.join`](ops/user.join.md) makes a node without an active
contract ask to join through a member of the swarm, its carrier. The carrier
files the join request and a proposal of the membership in SwarmState with
[`user.carry_join`](ops/user.carry_join.md), the joiner signs the proposal in
that session, and the user signs it by approving the request with
[`user.answer_request`](ops/user.answer_request.md) ([Joins](#joins)).
[`user.adopt`](ops/user.adopt.md) starts the same join from the carrier: a member
asks a node without an active contract to join through it. When the member
itself or its manager starts it, and the member holds ManageSwarm, the member
issues the Membership and signs it with its node key, and no user key signs.
[`user.introduce`](ops/user.introduce.md) makes two members meet: this node
links to the named node, the two exchange their Memberships with
[`user.exchange_membership`](ops/user.exchange_membership.md), and they
synchronise SwarmState in both directions, with no contract pushed. `user.expel` needs
`mod.user.admin_swarm_action`, signs the ban with the user key and adds it to
SwarmState; the list of bans is inspectable via `user.list_expelled`. Banned
nodes hold a `mod.user.signed_expulsion`. A node asks for a ban with
[`user.file_expel_request`](ops/user.file_expel_request.md), which files an
expel request that is answered with
[`user.answer_request`](ops/user.answer_request.md).

The user module applies no admission policy. A join, an app's registration, the
permits of an app and a ban are requests in SwarmState that the user, or a node
that auth allows, answers ([Requests and answers](#requests-and-answers)).

A node emits a
[`mod.user.swarm_member_joined`](types/mod.user.swarm_member_joined.md) or
[`mod.user.swarm_member_left`](types/mod.user.swarm_member_left.md) event for
each node that enters or leaves its local swarm member set, and a
[`mod.user.swarm_member_power_changed`](types/mod.user.swarm_member_power_changed.md)
event for each member whose management contracts in force change
([Events](#events)).

The module reads no setting from `user.yaml`. A `user.yaml` that sets a removed
key, `reconcile_interval`, `sibling_sync_interval`, `sibling_sync_disabled` or
`policies`, is refused, and the node does not start.

`mod.user.see_swarm_action` covers every read except `user.contract`,
[`user.mnemonic`](ops/user.mnemonic.md) and
[`user.derive_identity`](ops/user.derive_identity.md) —
`user.info`, `user.list_siblings`, `user.swarm_status`, `user.list_expelled`,
[`user.swarm_requests`](ops/user.swarm_requests.md) and
[`user.follow_swarm_state`](ops/user.follow_swarm_state.md).
[`user.exchange_membership`](ops/user.exchange_membership.md) asks for it after
it adds the caller's Membership. A member reads the entries themselves as files
of this node's VFS with [`vfs.read`](../vfs/ops/vfs.read.md), which asks for
[`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md)
([Synchronisation](#synchronisation)).
`user.contract` asks for no action and answers every directly linked caller.
`mod.user.admin_swarm_action` covers [`user.expel`](ops/user.expel.md) and
[`user.introduce`](ops/user.introduce.md).
[`user.adopt`](ops/user.adopt.md) asks for
[`mod.user.adopt_node_action`](types/mod.user.adopt_node_action.md), which a
node-local handler allows the node itself, its manager and the user, and no
contract passes on.
[`user.answer_request`](ops/user.answer_request.md) asks for the approve action
of the request's kind ([Requests and answers](#requests-and-answers)). The
handler of each decides who holds it ([auth, Authority in a
swarm](../auth/README.md#authority-in-a-swarm)): the user and every node that
holds ManageSwarm hold `mod.user.admin_swarm_action`, each on every node but
its own, and pass it on only through a contract they sign. Every swarm member
holds `mod.user.see_swarm_action`. Acting as the user (`mod.auth.sudo_action`
with the user as `AsID`) needs the user key or a contract chain from the user
key; no Membership and no management contract grants it. No node relays as the
user: a node relays only for an app it hosts, and no node makes the user its
app ([App Routing, Reach](../../topics/app-routing.md#reach)).

A node follows the SwarmState of every node it holds a link with, while the
node has a user and the linked node is not banned
([Synchronisation](#synchronisation)). It follows any linked node, not only the
members, since a node that has just claimed knows no member yet, and a linked
node that is not a member refuses the follow. Each new link to a node reopens
the follow over that link once the stream of the old one ends. Memberships,
contracts and expulsions reach the members through SwarmState alone: a node
pushes no contract to a member and accepts no pushed contract.

[`user.introduce`](ops/user.introduce.md) makes this node meet a member that no
member links yet. This node calls
[`user.exchange_membership`](ops/user.exchange_membership.md) on the member and
sends its own Membership. The member admits it by its signatures and its
anchor, as it admits every entry ([Admission](#admission)), authorizes this node
and answers its own Membership, which this node admits the same way. Each node
then follows the other as it follows every member. The exchange is a query this
node makes and the member answers, and no push.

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
only when its user issued it and it names the node or a node in the node's
chain, and then leaves the swarm: it closes its links with the members and
clears its active contract.

An expulsion also voids the nodes below the expelled node: the nodes whose
Membership rests on it through a chain ([Memberships](#memberships)). A node
that stores the expulsion closes its links with each node it voids, drops it
from its siblings, and pushes the expulsion once to each voided node it is
linked with. A voided node is not banned: once it has left, it may join again.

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
the subject's signature, subject identity match, remaining validity, and that
it is a Membership — so a stored value that fails validation never takes
effect. An active contract that is no Membership, such as a claim made before
the management contracts, is cleared when the node starts, and the node is
claimed again: no earlier claim carries over.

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
| [`mod.apphost.signed_custom_request`](../apphost/types/mod.apphost.signed_custom_request.md) | the app's host |
| [`mod.apphost.signed_custom_request_result`](../apphost/types/mod.apphost.signed_custom_request_result.md) | the app's host |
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
request yields is a contract, an expulsion, or for an app request its host's
result, and a contract's authority is its own two signatures
([Two signatures](#two-signatures)).
[`user.answer_request`](ops/user.answer_request.md) answers a request on a
node, signed with that node's key or with the user key, never with the caller's
own. Its `as` argument names the key, and each kind has its own default: the
user key for joins, expel requests and app requests of level `user`; the node
key for app registrations, contract requests, app requests of level
`manage_swarm`, and every decline. The caller needs the approve action of the
request's kind, as the action's page states it: the user; every node that
holds ManageSwarm, for joins and expel requests on every node but its own, and
for app requests only of level `manage_swarm`; an identity that holds the
action through a contract chain from either; and the node's appointed manager
for a query that originates on the node. The manager holds
every approve action by appointment, never by contract, and gets no power that
its node and the user lack. Only the user, the manager and a caller that may
sign as the user choose the user key
([`user.answer_request`, Signers](ops/user.answer_request.md#signers)).

So an answer adds a node only with the user key's signature on its
Membership. A ManageSwarm holder also adds nodes with its own node key, through
[`user.adopt`](ops/user.adopt.md). The manager may ask its node for the user
key's signature, locally. The approve actions stay ones that no request may ask
for.

`user.answer_request` approves a request by its kind:

* An app registration request is approved with a `mod.user.signed_approval`.
  The host mints the app once an approval stands whose issuer may approve now,
  and issues the app its hosted_app contract, which names the request and is
  its result ([`apphost.register`](../apphost/ops/apphost.register.md)).
* A contract request is approved with a `mod.user.signed_approval`, the
  `mod.user.signed_contract_proposal` of the contract from the approving node to
  the filer, and the approving node's signature on that contract. With the user
  key the contract is from the user, and the user key signs the approval and the
  contract. The filer signs it as subject ([App grants](#app-grants)).
* A join request is approved with the user key's signature on the Membership
  that the carrier proposed, so by the user, by the manager or by a caller
  that may sign as the user. It has no approval ([Joins](#joins)). A Membership that a carrier
  issues when it adopts the joiner is signed by the carrier, needs no answer,
  and is still the request's result.
* An expel request is approved with a `mod.user.signed_expulsion` that the
  user key signs and that names the request (a ManageSwarm holder's expel:
  pending operator decision).
* An app request is approved with a `mod.user.signed_approval`, by the user key
  for a request of level `user`, and by the user key or the node key of a node
  that holds ManageSwarm for a request of level `manage_swarm`. The host then
  writes the request's result and tells the app
  ([apphost, App requests](../apphost/README.md#app-requests)).
* Any request may be closed by a decline.

A decline is a trace and grants nothing: it ends the automatic answer of the node
that signs it, and a decline the user key signs ends the automatic answer of
every node; it does nothing else. It does not change the request's status and
does not end a `user.join` or an `apphost.request_contract` that waits for the
request's result. It takes nothing back: a contract that both parties already
signed keeps its authority, and a signed expulsion stays. A contract is taken
back only by expelling a party in its chain, or when it expires. The swarm
cannot revoke a single contract, and an app contract lasts up to 3650 days, so a
grant given in error lasts until its host is expelled or it expires. An app
request is the one exception: its host acts on a decline whose issuer may
answer the request as it acts on an approval, and writes a result that ends the
request as declined.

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
approves, or the carrier as its issuer when it adopts the joiner), an app's
contract (the host signs as subject), and `user.bootstrap`.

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

* A Membership rests on its issuer. One the user key issued rests on the user.
  One a node issued rests on a Membership and a ManageSwarm contract of that
  node in the set, each expiring no earlier than it and resting on the user in
  at most three node-issued links. A Membership whose chain ends at an issuer
  other than the swarm's user, a former user included, is refused as not yet.
  A contract that names the member permit and is no Membership is rejected: it
  is a Membership or nothing ([Memberships](#memberships)).
* A management contract rests on a Membership of its subject that expires no
  earlier than it, and on its issuer: the user key, or a member whose
  ManageSwarm contract in the set expires no earlier than it. One that carries
  any permit beside its one management permit, a `Delegation` above 0 or
  constraints, or whose subject is the user or its issuer, is rejected
  ([Management contracts](#management-contracts)).
* A hosted_app contract, one with a
  [`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md)
  permit, rests on its issuer, the app's host, as a member. One that carries
  any permit beside it, a `Delegation` above 0 or constraints, or whose subject
  is the user or its issuer, is rejected
  ([App Routing, Reach](../../topics/app-routing.md#reach)). A mailbox's hosting
  contract, one with a
  [`mod.messaging.host_mailbox_action`](../messaging/types/mod.messaging.host_mailbox_action.md)
  permit, follows the same rule. Any other contract rests on its issuer or its
  subject, the user or a member.
* An expulsion rests on the user key as its issuer, and its subject is not the
  user.
* A request rests on its signer, the filer or the carrier of a join request, as
  a member. An approval or a decline rests on its signer, the user or a member.
* The result of an app request rests on the request and on the answer it names,
  which the set must hold. Its signer is the request's filer, and the answer is
  an approval for `approved` or a decline for `declined` that names the request.
  For a request of level `user`, the answer's issuer is the user
  ([`mod.apphost.custom_request_result`](../apphost/types/mod.apphost.custom_request_result.md)).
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
which the user, or a node that holds ManageSwarm, admits the subject to the
swarm. There is no separate membership
wire type: SwarmState stores a Membership as a `mod.auth.signed_contract` in
`contracts`.

A contract is a Membership when it carries exactly one permit,
[`mod.user.member_action`](types/mod.user.member_action.md), with no
constraints and a `Delegation` of 0. A contract that carries any other permit
beside it, or that delegates or constrains it, is no Membership: it makes no
node a member, and SwarmState rejects it ([Admission](#admission)). Reading a
contract as a Membership checks neither its signatures, its expiry nor the
user's expels.

A new Membership carries that permit and an expiry. Its `RequestID` names the
join request it answers, or is `null` when the user key signs it directly, as in
the claim. The permit puts the word `member` in the contract's signable text, so
a Coldcard shows it, for example:

```
<issuer> grants <subject> member depth 0 until 2027-11-25 10:00:00
```

A Membership makes its subject part of the swarm and gives it nothing more:
connectivity with the swarm's nodes
([`mod.nodes.connect_action`](../nodes/types/mod.nodes.connect_action.md)),
relaying and hosting in the swarm, reading and syncing SwarmState as itself
([`mod.user.see_swarm_action`](types/mod.user.see_swarm_action.md)), carrying
joins and filing requests. Every power beyond that is a management contract
([Management contracts](#management-contracts)).

**Who issues.** The user key issues a Membership when a join request is
approved on a node that can sign with the user key: the approval is the user
key's signature on the Membership ([Joins](#joins)). A node that holds ManageSwarm also issues a Membership
itself, signed with its node key, when the node or its manager brings a node in
with [`user.adopt`](ops/user.adopt.md). No other node issues one.

**Chains.** A Membership that a node issued rests on that node's own
Membership and ManageSwarm contract, and a node may have received either from a
node in turn. These contracts, up to the user, are the Membership's chain. A
Membership or a management contract counts only when its chain reaches the user
in at most three node-issued links, and a node-issued Membership expires no
later than its issuer's Membership and ManageSwarm contract.

**Read.** A Membership the user issued counts while it is in force and its
subject is not expelled. One a node issued counts while, besides, its issuer
holds a Membership and a ManageSwarm contract that count, and is not expelled.
So expelling a node voids every Membership below it on every node that holds
the expulsion: the Memberships it issued, and those that rest on a
ManageSwarm contract it issued ([`user.expel`](ops/user.expel.md)). A voided
node is no member and holds no power. It is not banned, and it leaves the swarm
once it learns of the expulsion.

**The swarm's user.** A node's swarm user is the issuer of the root of its
Membership's chain: the issuer of its Membership when the user issued it. A
node that joins through a carrier reads the carrier's chain
([`user.carry_join`](ops/user.carry_join.md)), adds it to SwarmState before it
claims, and stores the user apart from its active contract.
[`user.info`](ops/user.info.md) reports the user in `User`.

A node holds one Membership in force at a time. A second adds nothing and grows
the set, so a carrier files no join for a node whose Membership is in force,
and an approval signs nothing for it
([`user.answer_request`](ops/user.answer_request.md)). A node may have stored
several, for example after joining again once the first expired. The view reads
the one that expires last.

### Management contracts

A management contract gives a member node a power beyond its Membership. A
node gets and loses each without touching its Membership. There are two:

| Contract | Permit | Word | Gives |
|----------|--------|------|-------|
| ManageSwarm | [`mod.user.manage_swarm_action`](types/mod.user.manage_swarm_action.md) | `manage_swarm` | Approving app registrations, contract requests and app requests of level `manage_swarm`; on every node but its own, the approve actions of joins and expel requests, and introducing and expelling nodes; bringing nodes in with its node key; administering the network, reading node state, reading and changing every VFS, discovering every service, using blueprints, reading the swarm through a contract; issuing management contracts |
| ManageUserData | [`mod.user.manage_user_data_action`](types/mod.user.manage_user_data_action.md) | `manage_user_data` | Reading objects |

No handler answers a management permit itself. The handler of each concrete
action checks whether the actor holds the management contract the action
needs, and allows the action when it does. Whether a holder passes the action
on through a contract it signs depends on that handler, as for every action
([auth, Authority in a swarm](../auth/README.md#authority-in-a-swarm)).

* **Shape.** A management contract carries exactly one management permit, with
  no constraints, a `Delegation` of 0 and no `RequestID`. Its subject is a
  member node, neither the user nor its issuer.
* **Who issues.** The user key, or a node that holds ManageSwarm. A node that
  holds ManageUserData alone issues none.
  [`user.bootstrap`](ops/user.bootstrap.md) issues both, with the Membership, to
  the node it claims. No operation issues one to a member after it joins:
  today only the claim issues management contracts, also when it restores a
  node from the user's words (granting one after a join: pending operator
  decision).
* **Admission.** SwarmState admits a management contract once it holds a
  Membership of its subject that expires no earlier than the contract. A
  contract a node issued also needs a Membership of its issuer and a
  ManageSwarm contract to its issuer that expires no earlier than it
  ([Admission](#admission)).
* **Read.** A node holds a power while SwarmState holds a management contract
  of that permit to it that is in force, the node is a member in force and not
  expelled, and the contract's issuer is the user or a node that holds
  ManageSwarm at the time of the read. A contract a node issued counts only
  when it reaches the user in at most three node-issued links: its issuer's
  ManageSwarm contract, that contract's issuer's, and so on.
* **End.** A management contract ends at its expiry, which is no later than its
  subject's Membership, or when its subject is expelled. Every management
  contract and every Membership a node issued is void once that node no longer
  holds ManageSwarm, because its own contract expired or it was expelled. No entry takes back a
  single management contract.

A node that holds ManageSwarm holds the approve actions of join and expel
requests, and [`mod.user.admin_swarm_action`](types/mod.user.admin_swarm_action.md),
on every node but its own. The Membership that answers a join request carries
the user key's signature, and only the user, the node's manager and a caller
that may sign as the user choose that key
([`user.answer_request`, Signers](ops/user.answer_request.md#signers)), so a
holder does not answer a join request as itself. An expulsion carries the user
key's signature too (a ManageSwarm holder's expel: pending operator decision).
A holder brings nodes in without the user key: [`user.adopt`](ops/user.adopt.md) on the holder, called by the holder
itself or its manager, makes the holder the issuer of the new node's
Membership, signed with its node key ([Joins](#joins)).

The claim signs a Membership and both management contracts, so a claimed node,
and a node restored from the user's words, holds every power.

### App grants

An app holds one contract from its registration: the host's hosted_app
contract to it
([`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md)),
which makes the app reachable and grants it no other action
([App Routing](../../topics/app-routing.md#the-contract-a-host-issues)). An
app's permits come from the swarm through the app's host. The grant is two
contracts, each with both signatures, except on the filer's own node with the
node key (below):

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
  Auth allows it to the user, to every node that holds ManageSwarm, and to an
  identity that holds it through a contract chain from either, for a request of a
  member that the caller did not file and whose permits a request may ask for
  ([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md)), and
  to the node's appointed manager for a query that originates on the node. The
  signer is the issuer of the contract, the approving node or, with
  `as=user`, the user, so auth must allow the signer the action too.
* **As the user.** With `as=user` the approver is the user: the approving node
  proposes a contract from the user to the host, and the user key signs the
  approval and the contract as its issuer. The chain is app -> host -> user,
  and the contract has no bound from a node's ManageSwarm contract. The filer's
  own node answers the same way with `as=user`.
* **One contract on the filer's node.** When the request is approved with the
  node key on the node that filed it, and that node holds ManageSwarm, the grant
  is one contract: the host's to the app, each permit at `Delegation` 0, which the host
  signs as both parties. No approver's contract exists, and the host heads the
  chain ([`user.answer_request`](ops/user.answer_request.md)).
* **Delegation.** The approver's contract to the host holds every permit of the
  request, each with a `Delegation` of 1 (`apphost.request_contract` files every
  permit with `Delegation` 0), so that the host may pass it on to the app. The
  host's contract to the app carries the same permits with `Delegation` 0.
* **The host is in every chain.** The contract from the approver expires 3650
  days after the request's `FiledAt` at the latest, and a contract from a node
  no later than that node's ManageSwarm contract. The expiry nests: the app's contract ends no later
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
  contract, so the chain carries none of the user powers
  ([auth, Authority in a swarm](../auth/README.md#authority-in-a-swarm)), even
  when the user key approved the request. An app that needs one of them holds a
  contract the user key issues to the app itself. This protocol defines no
  operation that requests such a contract.

### Joins

A joiner is not a member and cannot read SwarmState, so the proposal of its
membership cannot travel to it through the set. It signs while it is connected
to its carrier, a member of the swarm:
[`user.carry_join`](ops/user.carry_join.md) runs in one session. The carrier
proposes the membership, the joiner signs first, and the membership's issuer
decides: the user, or the carrier itself when it holds ManageSwarm and adopts
the joiner (below).

1. The carrier sends its chain, root first, then its own membership; the joiner
   takes the user from the issuer of the root. It files in SwarmState a join
   request for the joiner, and a proposal of the joiner's Membership: a
   contract from the user, or from the carrier when it adopts the joiner, to
   the joiner that carries the member permit alone.
2. The joiner checks that the proposal is its Membership, signs the contract as
   subject, and sends the signature back. The carrier adds it to SwarmState.
3. The user, the manager, or a caller that may sign as the user approves the
   join request with [`user.answer_request`](ops/user.answer_request.md) on a
   node that can sign with the user key. The answer is the user key's
   signature on the same contract.
   Before the joiner's signature is in the set, the answer is `joiner has not
   signed its membership`. When the carrier issues the contract, the carrier
   signs it instead, as its issuer, with its node key, and no answer is needed.
4. With both signatures in the set, every node that holds them assembles the
   membership. The carrier sends it to the joiner, which adds the carrier's
   chain to its SwarmState, stores the swarm's user and holds the membership as
   its active contract.

The diagram draws one join whose Membership the user issues. The numbers name
the steps above, and the dotted arrows are the pull of SwarmState
([Synchronisation](#synchronisation)). The user's approval is drawn in the lane
of the node that holds the user key. When the carrier adopts the joiner as a
holder, the carrier signs step (3) itself, and the lane of the user key holder
stays empty.

```text
Caller           Joiner               Carrier              User key holder
  |                |                     |                     |
  |-- user.join -->|                     |                     |
  |                |-- user.carry_join ->|                     |
  |                |                     | files or reuses the |
  |                |                     | request and the     |
  |                |                     | proposal (1)        |
  |                |<-- its chain -------|                     |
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

The carrier files the request and the proposal before it sends its chain and
its own membership, so both stay in SwarmState when the joiner then refuses the
join.
When SwarmState already holds a membership of the joiner in force, the carrier
files nothing: it sends that membership right after its own, then `eos`. When
the request's `Timeout` passes before the membership exists, the carrier
answers `request expired`. The diagram leaves out the route that
[`user.join`](ops/user.join.md) looks for before it calls the carrier, and a
joiner that leaves before the end, which re-attaches to the same request when it
calls again.

The membership expires 365 days after the request's `FiledAt`, not after the
time of signing. A membership the carrier issues expires no later than the
carrier's own Membership and ManageSwarm contract. A joiner that calls again after a dropped connection
re-attaches to the same open request and receives the same membership body.

* The carrier signs no membership, except as its issuer when it adopts the
  joiner as a holder: otherwise the answer decides whether the joiner receives
  one.
* The carrier refuses a joiner the user has expelled. It files at most 4 open
  join requests for one joiner and 64 in all, and answers `too many open join
  requests` beyond that.
* The membership's `RequestID` is the join request's entry ID. A request that
  the user does not answer within its hour expires, and the joiner calls again to
  file a new one.

A member starts the same join with [`user.adopt`](ops/user.adopt.md). The member
asks a node without an active contract to run [`user.join`](ops/user.join.md)
through it, as an invitation: the node admits the query only over a link from
the carrier it names, only while it holds no active contract, and not in nearby
mode Silent. The four steps above follow, with the member as the carrier. The
caller needs
[`mod.user.adopt_node_action`](types/mod.user.adopt_node_action.md), which a
node-local handler allows the member itself, its manager and the user, and no
contract passes on. The caller decides who issues the Membership:

* The user: the user issues it. When the member can sign with the user key, it
  answers the request in the same call, which is the user's approval.
  Otherwise the request stays open until it is approved with
  `user.answer_request` on a node that can sign with the user key, as in step
  (3) above.
* The member itself or its manager, on a member that holds ManageSwarm: the
  member issues it. The member proposes the contract with itself as issuer,
  expiring no later than its own Membership and ManageSwarm contract, and signs
  it with its node key once the joiner has signed. No user key signs.
* The member itself or its manager, on a member that does not hold
  ManageSwarm: the user issues it, and the request waits for an approval as
  above.

The member keeps the adoption in memory while `user.adopt` runs, and proposes
itself as the issuer only for a joiner it adopts that way. A node that asks a
holder to carry its join gets a Membership from the user, so no member obtains
a Membership from a holder by filing its own request. A restart drops the
record, and the caller calls `user.adopt` again. The adoption adds no entry type
to SwarmState: the joiner signs the proposal, and the issuer signs it too.

### Synchronisation

Each node's copy of SwarmState lives in the node's own [VFS](../vfs/README.md),
owned by the node identity, under `/swarmstate/<object type>/<object id>`. A
merge is a union: nothing is overwritten or deleted. The node checks every entry
from every route before it stores it, and every stored entry again when it
starts: an entry that fails, or a file outside the folder of its entry's object
type, is left out of the copy and never admitted.

A node pulls, and nothing is pushed. The peer lists its copy, and the node reads
the files it lacks:

* [`user.follow_swarm_state`](ops/user.follow_swarm_state.md) streams the names
  `<object type>/<object id>` of the stored entries, and with `follow` the names
  of the entries stored later;
* [`vfs.read`](../vfs/ops/vfs.read.md) of `/swarmstate/<object type>/<object
  id>` on the peer's VFS answers the bytes of one entry's file.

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
  |<-- its entry names, in order, then eos ---------|
  |<-- the name of each entry it adds later --------|
  | skips the IDs it holds, IDs it rejected         |
  | since it started, and entries over 64 KiB       |
  |-- vfs.read /swarmstate/<type>/<id> ------------>|
  |                                                 | checks the read of
  |                                                 | /swarmstate for a member
  |<-- the file's bytes, as stored -----------------|
  | one query per file; decodes the entry and       |
  | drops one whose ID is not its name; adds it:    |
  |   accepted: stored, its hooks run               |
  |   not yet: held, added again as the             |
  |            set grows                            |
  |   rejected: not fetched again until             |
  |             the node restarts                   |
  |                                                 |
  | the stream ends, the peer still linked:         |
  | reopen after 1 s, doubling up to 1 min          |
```

`user.follow_swarm_state` serves the holders of `mod.user.see_swarm_action`:
the user, this node and every member of the swarm. `vfs.read` serves every
member the folder `/swarmstate` of the node's own VFS and every path under it,
by a node-local rule of
[`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md): a member reads
them acting as itself and passes the read on to nobody. A node that is not a
member, and a node the user expelled, are refused. The rule allows no other path
and no write. The identities that read every VFS, the user, this node and every
node that holds ManageSwarm among them, read these files too
([vfs](../vfs/README.md)).

A member reads the files as they are stored, a file the node left out of its
copy included, such as a file planted under `/swarmstate` or one outside the
folder of its entry's object type. The follow lists no such file, and the
follower checks every entry it reads as it checks every entry from every route,
so a file that fails is never admitted: the follower's reader rejects it.

A node follows each linked node with `user.follow_swarm_state`, `follow` set to
`true`, and reads each entry it lacks with `vfs.read`, one file per query, as
itself. It reads no entry larger than 64 KiB, the largest the store admits, and
stops reading a file once it passes that size, so the store refuses it. An entry
of a type this node has no blueprint for is rejected, and not fetched again until
the node restarts. A follow that ends while the node
stays linked reopens after a delay that starts at 1 second and doubles up to 1
minute. It does not reopen after a refusal by a node that is not a member, or
when the copy is full. Every 30 seconds, plus up to 10 % of that, the node
indexes the files of its copy that were written without its store.

Two members that no member links hold none of each other's Membership, so each
would refuse the other's follow and the other's reads.
[`user.introduce`](ops/user.introduce.md) makes them exchange their Memberships
first, with [`user.exchange_membership`](ops/user.exchange_membership.md).

### Events

The module emits no event for an entry of SwarmState. The only events it emits,
as a `mod.events.event` to the node's own receivers
([events](../events/README.md)), are
[`mod.user.swarm_member_joined`](types/mod.user.swarm_member_joined.md) and
[`mod.user.swarm_member_left`](types/mod.user.swarm_member_left.md), one for
each node that enters or leaves the local swarm member set, and
[`mod.user.swarm_member_power_changed`](types/mod.user.swarm_member_power_changed.md),
one for each member whose management contracts in force change. A receiver
reads the stored entries with the operations of
[Synchronisation](#synchronisation).

One observer derives all three from SwarmState. It runs a pass after each entry
SwarmState admits, once the entry's hooks have run, after each change of the
active contract, and at a timed wake: the earliest future `ExpiresAt` of the
Membership of a member other than this node, or of a management contract of a
member. A pass reads the members, the nodes whose Membership counts at that
moment ([Memberships](#memberships)), and the management contracts each member
holds. It compares them with what it read at the pass that last emitted events,
emits the events of the difference, and links to the members and drops the
link tasks of the nodes that left from the same set. The set the node holds when
it starts emits no event. While the node does not yet know the user's
expulsions, a pass emits nothing and drops no link task. An event arrives one
pass after the entry that causes it, not within the call that adds the entry.

[`mod.user.swarm_node_banned`](types/mod.user.swarm_node_banned.md) is defined,
and the module does not emit it.
