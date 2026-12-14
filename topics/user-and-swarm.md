# User and Swarm

A [`User`](../core-definitions/user.md) owns nodes, and the nodes one user owns
form that user's [`Swarm`](../core-definitions/swarm.md). This page explains
both in plain words, then shows how a node gets its owner: claimed for a user
from the user's words or from the user's key on a signer, or taken into a swarm
the user already runs. [Node Setup](node-setup.md) explains the node states and
the manager this page relies on.

## What a user is

A user is a person, represented on the network by an
[`Identity`](../core-definitions/identity.md): a key derived from words the
person keeps. A user sends no queries itself. It acts through the nodes it
controls, and it proves that control by signing a
[`Contract`](../core-definitions/contract.md) with each node: the user is the
issuer, the node is the subject, and the contract says "this node acts for
me". A node holding such a contract, active and unexpired, is `claimed`, and
the user is its owner. A node that a node holding ManageSwarm brought in holds
its contract from that node instead, and its owner is still the user, at the
root of that node's chain ([A holder brings a node in](#a-holder-brings-a-node-in)).

A node claimed from words keeps the user's private key, and the words for a
later backup, so it can sign as the user, for example when the user answers a
join request. A node claimed with the key on a signer, such as a Coldcard,
keeps neither: the device signs.

## What a swarm is

A swarm is a group of nodes that check each other's membership themselves.
The nodes one user owns form that user's swarm. From a node's point of view,
the swarm of its own user is its [`Local Swarm`](../core-definitions/local-swarm.md).

* A node is a member while it holds a Membership in force: a contract to the
  node, from the user or from a node that holds ManageSwarm, that both its
  issuer and the node signed, with the one member permit and nothing else. The
  claim makes one, and so does every join.
* A Membership makes a node a member and gives it nothing more. A power beyond
  membership is a management contract, a contract of its own from the user, or
  from a node that holds ManageSwarm, to a member node
  ([user, Management contracts](../protocols/user/README.md#management-contracts)):

  | The node holds | The node |
  |----------------|----------|
  | a [Membership](../protocols/user/README.md#memberships) | links to the swarm's nodes, reads and syncs SwarmState |
  | [ManageUserData](../protocols/user/types/mod.user.manage_user_data_action.md) | also reads objects as itself |
  | [ManageSwarm](../protocols/user/types/mod.user.manage_swarm_action.md) | also administers the node's network, reads node state, reads and changes every VFS, discovers every service, approves app registrations, contract requests and app requests of level `manage_swarm`, holds the approve actions of joins and expel requests on other nodes, brings nodes in with its node key, and gives management contracts |

  The claim issues a Membership and both management contracts. A join gives a
  Membership alone, and no operation yet gives a management contract to a node
  after it joins (pending operator decision). A node gets and loses a management contract without
  touching its Membership. A management contract ends at its expiry, which is
  no later than the Membership's, or when its holder is expelled: the swarm
  takes back no single management contract.
* The swarm shares one record, SwarmState: a grow-only set of signed entries.
  Memberships, the user's expulsions, join requests and their answers, app
  registrations and the contracts of the apps the members host are entries.
  Every member keeps the same set in its own [VFS](../protocols/vfs/README.md)
  under `/swarmstate`, each entry as the file `/swarmstate/<object type>/<entry
  ID>`. A node admits an entry only when it rests on the user or
  on a member, and an entry that rests on neither is never stored or passed on.
  [User State](user-state.md#swarmstate-entries) draws the entries and how they
  name the requests.
* A node with a user pulls what it lacks from every linked peer: it lists the
  peer's set with
  [`user.follow_swarm_state`](../protocols/user/ops/user.follow_swarm_state.md)
  and reads each entry it lacks as a file of the peer's VFS with
  [`vfs.read`](../protocols/vfs/ops/vfs.read.md). A peer answers the user,
  itself and every node whose membership it holds, and the node checks every
  file it reads as it checks every entry.
  Memberships, expulsions and the hosted_app contracts of apps travel in the set
  and in no other way.
* One expulsion travels outside the set, because the expelled node can no longer
  read the set. The node that signs it with
  [`user.expel`](../protocols/user/ops/user.expel.md), and every node linked
  with the expelled node when it stores it, pushes it to the expelled node once.
  Every node that holds it pushes it again at each new link to the expelled
  node. A node refuses links with an expelled node once that node has answered
  its own expulsion from this node; until then it admits them, so the expelled
  node can receive its expulsion.
* The user and every member may read the swarm, for example with
  [`user.info`](../protocols/user/ops/user.info.md) and
  [`user.list_siblings`](../protocols/user/ops/user.list_siblings.md).
* The user may change the swarm: approve the join of a node with
  [`user.answer_request`](../protocols/user/ops/user.answer_request.md), or
  expel one for good with
  [`user.expel`](../protocols/user/ops/user.expel.md). A node that holds
  ManageSwarm may also bring a node in with
  [`user.adopt`](../protocols/user/ops/user.adopt.md), signing its Membership
  with its own node key.

[user](../protocols/user/README.md) describes the protocol.

## Claiming a node

Claiming makes a user the owner of a node that has none: afterwards the node
holds an active contract that the user issues to the node. The claim runs as
[one call](#one-call), `user.bootstrap`, in one of three modes. A node can also
[join a swarm](#joining-a-swarm) that already runs.

### The user key

* A `User` identity is a `secp256k1` key derived from BIP-39 words along the
  BIP-32 path `m/1791'/0'/0'/0/0`. A Coldcard derives its Astral key on the same
  path, so one set of words derives one `User` on a Coldcard and in software.
* The words are the user's backup. A claim with words stores them on the
  node, and [`user.mnemonic`](../protocols/user/ops/user.mnemonic.md) answers
  them to the user or the manager; `user.forget_mnemonic` deletes them. A lost
  set of words cannot be recovered from a node that never held them.
* A BIP-39 passphrase is optional. The same words with another passphrase derive
  another `User`. The node never stores the passphrase.
* The key lives on the node that claimed with words. A member that joined
  holds no copy: the user answers a join on the node that holds the key, or on
  the node whose signer holds it. A node that holds ManageSwarm brings nodes in
  without the key ([A holder brings a node in](#a-holder-brings-a-node-in)).

### Who may claim

* The claim runs on the node, from a local session.
  [`user.derive_identity`](../protocols/user/ops/user.derive_identity.md),
  [`user.bootstrap`](../protocols/user/ops/user.bootstrap.md) and
  [`user.join`](../protocols/user/ops/user.join.md) refuse a query of origin
  `network`, `mcp` or any other origin than local.
* `user.bootstrap` and `user.join` admit two callers: the node and the
  [manager](node-setup.md#the-manager). The manager calls with its [App](../core-definitions/app.md) token. A session with
  the node's token acts as the node.
* A `fresh` or `unclaimed` node also admits one `user.join` query that is not
  local and comes from neither caller: an invitation over a link from the
  carrier it names
  ([user.join, Invitation](../protocols/user/ops/user.join.md#invitation)).
  A member sends it with [`user.adopt`](../protocols/user/ops/user.adopt.md).
* The default gate admits the claim operations on an `unclaimed` node, to a
  session with a token. A `fresh` node appoints a manager first
  ([Node Policies](node-policies.md#the-gate)).
* The node's token is a token that `tokens:` in `apphost.yaml` maps to
  `localnode`.

```yaml
tokens:
  "<node token>": localnode
```

* `user.bootstrap`, and `user.join` run directly or through `user.adopt`, are
  the two claim paths. `user.bootstrap` signs the three claim contracts itself:
  with the user key, and with the node's own key as the subject. A join takes
  the Membership its issuer signed: the user, or a node that holds ManageSwarm
  and adopted the node.

### One call

[`user.bootstrap`](../protocols/user/ops/user.bootstrap.md) signs the claim,
three contracts from the user to the node: a Membership, a ManageSwarm contract
and a ManageUserData contract. It activates the Membership and issues an access
token for the user. With a Coldcard the claim takes three presses, one for each
contract, and stores nothing until all three are signed. It answers a
[`mod.user.bootstrap_result`](../protocols/user/types/mod.user.bootstrap_result.md).
The token authenticates the claiming app as the user, and its holder can ask
the node to sign with the user key.

The commands below run under the manager's token, on an `unclaimed` node
([Node Setup, Appointing the manager](node-setup.md#appointing-the-manager)):

```shellsession
$ export ASTRALD_APPHOST_TOKEN=k7m2q5x9r3v4n8p1
```

[`user.derive_identity`](../protocols/user/ops/user.derive_identity.md)
previews the claim. It answers the identity that words derive, with the
derivation of `user.bootstrap`, and changes nothing on the node. A client takes
the identity from the node and derives no key itself.

New identity: the node generates 24 words, the user records them, and the same
words claim the node.

```shellsession
$ astral-query user.derive_identity -generate true -out json
{"Type":"mod.user.derive_identity_result","Object":{"Identity":"02e96bd9...","Mnemonic":"penalty stadium garlic ... rifle fitness garage"}}
$ echo '{"Type":"string16","Object":"penalty stadium garlic ... rifle fitness garage"}' \
    | astral-query user.bootstrap -in json -out json
{"Type":"mod.user.bootstrap_result","Object":{"Identity":"02e96bd9...","Mnemonic":"","Token":"b9c2e1a3d4f5867a"}}
```

The generated words appear in the first reply only.
`user.bootstrap -generate true` generates the words and claims in one call; a
reply lost after that claim leaves the node owned by a user whose words only
the node holds, and `user.mnemonic` reads them back.

Existing identity: the user's words preview the identity, and the same words
claim the node. The replies carry an empty `Mnemonic`.

```shellsession
$ echo '{"Type":"string16","Object":"horse soldier ... term change"}' > words.json
$ astral-query user.derive_identity -in json -out json < words.json
{"Type":"mod.user.derive_identity_result","Object":{"Identity":"02564ba7...","Mnemonic":""}}
$ astral-query user.bootstrap -in json -out json < words.json
{"Type":"mod.user.bootstrap_result","Object":{"Identity":"02564ba7...","Mnemonic":"","Token":"b9c2e1a3d4f5867a"}}
```

Key on a signer: the node reads no words and signs the claim as the user
through the signer that holds the user's key, for example a Coldcard whose app
the manager opened with
[`crypto.register_signer`](../protocols/crypto/ops/crypto.register_signer.md)
([coldcard](../protocols/coldcard/README.md)). `user.bootstrap -key <user>`
takes the identity and no words, and refuses `-generate` and a passphrase.

```shellsession
$ astral-query user.bootstrap -key 02564ba7... -out json
{"Type":"mod.user.bootstrap_result","Object":{"Identity":"02564ba7...","Mnemonic":"","Token":"b9c2e1a3d4f5867a"}}
```

The call waits while the device asks for a press, 5 minutes by default
(`signer_timeout` in `crypto.yaml`), and does not retry. A press that does not
come answers an error and leaves the node `unclaimed`. A key the node itself
holds signs with no press, so the node or the manager may claim the node again
for that user.

The default gate admits `crypto.register_signer` on an `unclaimed` node, and
the node grants the binding to the manager alone, while it is unclaimed.

## Joining a swarm

A node joins the swarm of a user through a carrier, a member of that swarm.
The user key signs the Membership of every join the user approves. The new
node, the carrier and the user each do one part, and the carrier proposes while
the user decides:

1. The new node runs [`user.join`](../protocols/user/ops/user.join.md)
   `-node <carrier>` on itself, under the manager's token. The call asks the
   carrier to carry the join with
   [`user.carry_join`](../protocols/user/ops/user.carry_join.md).
2. The carrier files two entries in SwarmState, both signed with its node key: a
   join request, which stays answerable for 1 hour, and a proposal of the
   Membership that answers it, a contract from the user to the new node with the
   member permit alone. The new node reads the carrier's chain and own
   membership first, whose root names the user, then signs the proposal with its node key as the subject of
   the membership, and sends the signature back. The carrier adds it to
   SwarmState.
3. The user, the manager, or a caller that may sign as the user answers on a
   node that can sign with the user key. The request
   reaches that node through SwarmState.
   [`user.swarm_requests`](../protocols/user/ops/user.swarm_requests.md) lists
   every request with its status, and `user.answer_request` answers one.
   `approve` signs the proposal with the user key; with the new node's
   signature already in the set, the membership is complete, and every node that
   holds both signatures assembles it. A Coldcard signs after the user presses
   the device. `decline` signs a decline, which grants nothing and ends
   nothing.
4. The carrier hands the membership to the new node, which holds it as its
   active contract and follows the SwarmState of its linked peers.

The new node's `user.join` waits through all four steps, as long as the caller
stays connected and the request lasts. The reply is the membership.

```shellsession
$ astral-query user.join -node 03b1... -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```

On a node that can sign with the user key, under the user's token or the
manager's. A join is answered with the user key when `-as` is left out:

```shellsession
$ astral-query user.swarm_requests -out json
{"Type":"object_id.sha256","Object":"data1rqceqtcaboxix35pcbnc56b14xkr7q4y8khzkrns88fan85m6suet"}
{"Type":"mod.user.request_status","Object":"open"}
{"Type":"mod.user.signed_join_request","Object":{...}}
{"Type":"eos","Object":""}
$ astral-query user.answer_request -id data1rqceqtcaboxix35pcbnc56b14xkr7q4y8khzkrns88fan85m6suet -answer approve -out json
{"Type":"mod.user.contract_signature","Object":{...}}
```

* The user, every node that holds ManageSwarm and the node's manager answer a
  join. The manager answers on its own node, under its own token, and the user
  key signs its answer: held by the node, or through a signer binding such as a
  Coldcard's, after a press. A node's own token and a node with a Membership
  alone hold no power to approve one, and `user.answer_request` answers `no
  power`. It refuses a query of origin `network`.
* The user's `approve` needs the new node's signature on the proposal. Before
  it, the answer is `joiner has not signed its membership`.
* The user's `approve` refuses a new node that holds a membership in force,
  with `node is already a swarm member`, unless SwarmState already holds the
  user's signature on that proposal. SwarmState never admits a join request a
  node carries for itself
  ([`mod.user.join_request`](../protocols/user/types/mod.user.join_request.md)).
* A request is `open` until the user's membership answers it, then
  `fulfilled`, or `expired` once its hour passes
  ([`mod.user.request_status`](../protocols/user/types/mod.user.request_status.md)).
* A node holds one Membership in force at a time: it joins again only after its
  Membership expires, 365 days after its join request was filed. Its powers
  come from management contracts, not from the join. An expelled node never
  joins again.
* A carrier refuses an expelled node with
  `identity expelled from swarm`, and a joiner that already has 4 open
  requests with it, or a carrier that holds 64 in all, with `too many open join
  requests`.
* The membership expires 365 days after the request was filed.

### A holder brings a node in

A node that holds ManageSwarm, such as a node that `user.bootstrap` claimed,
brings a node into the swarm without the user key. The holder itself, under the
node's token, or its manager runs
[`user.adopt`](../protocols/user/ops/user.adopt.md) on the holder:

```shellsession
$ astral-query user.adopt -node 02f7... -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```

* The holder is the carrier and the issuer. It proposes the new node's
  Membership from itself, the new node signs it as the subject, and the holder
  signs it as the issuer with its node key. Nothing waits for an answer.
* The Membership expires no later than the holder's own Membership and
  ManageSwarm contract.
* The new node reads the holder's chain up to the user, adds it to its
  SwarmState and stores the user as its swarm's user. `user.info` reports the
  user in `User`; the issuer of its `Contract` is the holder.
* Every member counts the new node while the holder's Membership and
  ManageSwarm count. A chain counts up to three node-issued links from the
  user.
* Expelling the holder, or a node above it in its chain, voids the new node:
  every member stops counting it, and the new node leaves the swarm when the
  expulsion reaches it.
* Only the node itself, its manager and the user may call `user.adopt`. A user
  caller gets a Membership from the user, as above. A node that asks the holder
  to carry its own join gets a Membership from the user too.

### Restarts and a late answer

A join keeps no state on the new node. Each recovery is to call `user.join`
again, through the same carrier:

* The new node, the carrier or the node that holds the key restarts, or the
  caller disconnects: the call re-attaches to the open request, and the request
  and its proposal stay in SwarmState.
* The user declines, then changes its mind: a decline does not end the join,
  and an `approve` before the hour ends still completes it.
* The user approves while the new node is offline: the membership is assembled
  in SwarmState, and the new node's next `user.join` through any member ends at
  once with it.
* The hour passes with no answer: the call answers `request expired`, and a
  later `user.join` files a new request.

A join through another carrier is a new request.

### The route between the nodes

A join needs a route between the two nodes. A node before the claim cannot
add an endpoint itself: the default gate refuses
[`nodes.add_endpoint`](../protocols/nodes/ops/nodes.add_endpoint.md) on an
`unclaimed` node, to the manager's token and the node's token alike. A new
node that knows no route answers `user.join` with `route not found`.

* For a join on a shared local network, the new node finds the carrier
  itself. `user.join` scans with [`nearby`](../protocols/nearby/README.md)
  and recognises the carrier's stealth hint by the node identity it is
  given, then reaches the carrier at its source IP on the TCP port its
  status carries, 1791 when it carries none ([`user.join`](../protocols/user/ops/user.join.md)). The carrier's
  nearby mode is Stealth, the default of a node with a user, or Visible. The
  new node learns the carrier's user identity from the hint before the
  carrier admits it.
* For any other join, the carrier opens a link to the new node with
  [`nodes.new_link`](../protocols/nodes/ops/nodes.new_link.md), and the join
  travels over that link. An endpoint the carrier knows does not give the
  new node a route back.

`nodes.new_link` runs on the carrier under the user's token. The new node's
endpoint is its address and the TCP port its `tcp.yaml` listens on, 1791 by
default. [Nodes](../core-definitions/node.md) of one user on a shared local network find each other through
`nearby`, which wakes the link to a member it sees.

A member advertises its local interface addresses to its siblings. A member
behind 1:1 NAT or a router port forward advertises its public address only
when its `tcp.yaml` lists it under `configEndpoints`
([tcp, Advertising a public or forwarded endpoint](../protocols/tcp/README.md#advertising-a-public-or-forwarded-endpoint)).
Without that entry a sibling off the member's network holds no TCP endpoint of
the member that it can dial. Automatic advertisement of an observed public
address is deferred to a later iteration.

### Joining from the new node

On a local network the new node shares with the carrier `03b1...`, on the
new node, under the manager's token:

```shellsession
$ astral-query user.join -node 03b1... -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
```

Elsewhere, on the carrier `03b1...`, under the user's token, open a link to the
new node `02f7...`:

```shellsession
$ astral-query nodes.new_link -identity 02f7... -endpoint tcp:192.168.1.30:1791 -out json
{"Type":"mod.nodes.link_info","Object":{...}}
```

Then run `user.join` on the new node as above.

`astral-query` exits after each command. A node set up from a shell runs
`user.join` in one session and answers the request in another, on the node
that can sign with the user key.

After the claim the user holds no token on the new node, and the manager's
token reads nothing of the swarm (`user.swarm_status` answers `not
permitted`). The user manages the new node from the carrier with
`<node>:<operation>`, or creates a token on it with the node's token and
[`apphost.create_token`](../protocols/apphost/ops/apphost.create_token.md)
`-identity <user>`.

## Replacing a node

A node claimed with the user's words is a member of the user's swarm, but no
other member holds its membership, and it holds none of theirs. A node answers
a peer's read of its SwarmState only for a node whose membership it holds, so
the two sides refuse each other, in both directions. This is the case when the
node that held the user's words is lost and a new node is claimed with the same
words, and the node stays alone until a member and the node are introduced.

[`user.introduce`](../protocols/user/ops/user.introduce.md), run by the user on
the restored node for a member, or on a member for the restored node, takes it
into the swarm: the member admits the restored node's membership because the
user key issued it. `user.join` refuses the restored node (`node already
claimed`).

* The lost node stays a member until its contract expires. `user.expel`, on a
  node that holds the user key, bans it for good.
* The user key stays with the node that holds it. A swarm whose key-holding
  node is lost approves joins again only once a node holds the key, which
  `user.bootstrap` with the words does. Until then a node that holds
  ManageSwarm still brings nodes in with `user.adopt`
  ([A holder brings a node in](#a-holder-brings-a-node-in)).

## Losing the owner

* The claim contracts of `user.bootstrap` expire 365 days after the claim, and a
  Membership a join gave expires 365 days after the join request was filed. A
  running node keeps an expired contract until it restarts.
* A user who expels a node bans it from the swarm for good. The node's active
  contract is cleared.
* A node that a holder brought in loses its owner when the user expels that
  holder, or a node above it in its chain. The node is not banned: it clears its
  active contract when the expulsion reaches it, and may join again.

Either way the node is `unclaimed` again, never `fresh`: it keeps its manager,
its identity and its tokens. It can be claimed again with `user.bootstrap` or
`user.join`.

## Swarms made before SwarmState

New swarms only: a node reads no contract, expulsion or signature of an earlier
format, and a swarm made before a change below is made again. Five changes
break a swarm that came before them.

* **Tiered memberships.** Before them a claim signed a contract that carried a
  swarm membership permit and no tier permit. A node with such an active
  contract finds that it is not a membership, logs `invalid active contract in
  store, clearing` and clears it. The node is `unclaimed`. The node that holds
  the user's words claims again once with `user.bootstrap` and the same words,
  which keeps the user, and every other node of the swarm then joins through it
  with `user.join`.
* **`RequestID` on contracts and expulsions.** The field changes the bytes of a
  contract and of an expulsion, so a node cannot read an active contract
  written before it, and a swarm claimed after the tiers and before this change
  claims once more. The node fails with the decode error and does not clear
  the contract. Reset the node ([Node Exposure, Reset](node-exposure.md#reset))
  and claim it again with the same words.
* **The signable text of a contract.** A key that signs only text, such as a
  Coldcard's, signs the contract's signable text, and a contract signed that way
  stops verifying when the text changes, as it does when astrald moves to the
  contract text of astral-go's main line. A Coldcard that claimed a node before
  then claims it again with `user.bootstrap -key`. A key that signs the hash,
  such as a software key the node holds, is not affected.
* **Management contracts.** Before them a membership carried one tier permit,
  `member`, `trusted` or `privileged`, and a claim signed a `privileged` one.
  Now only the member permit alone makes a Membership, and the powers are
  management contracts. A node whose active contract carries a `trusted` or
  `privileged` permit, every claimed node among them, finds that it is not a
  Membership, logs `invalid active contract in store, clearing` and clears it.
  The node is `unclaimed`. A node that joined as `member` keeps its Membership.
  The node that holds the user's words claims again with `user.bootstrap` and
  the same words, or with `user.bootstrap -key` when it kept the user key, with
  no press; a Coldcard asks three presses. `user.introduce` then takes it back
  to the members that kept their Membership, and every other node the change
  cleared joins again with `user.join`.
* **Hosted_app contracts.** Before them an app signed its host a relay
  contract: the app was the issuer and the node the subject. Now the host
  issues the app a hosted_app contract, and a node reads no relay contract.
  An app, a mailbox or an MCP agent registered before the change is reached by
  no node. Register each app again with
  [`apphost.register`](../protocols/apphost/ops/apphost.register.md), and
  create each mailbox and agent again: each gets a new identity and a new token
  ([App Routing, Upgrade](app-routing.md#upgrade)).

A node updated across several of these changes at once is claimed again once.

## Refusals

| Answer | Cause | Remedy |
|--------|-------|--------|
| `sys.register_manager`: `node is not fresh` | The node has a manager, has an active contract, or has held one before. | On an `unclaimed` node, claim with the manager's token or the node's token. A `claimed` node needs no setup. |
| `user.bootstrap`: `node already claimed` | The node has an active contract. | — |
| `user.bootstrap`: `not permitted` | The caller is neither the node nor the manager. | Call with the manager's App token, or with the node's own token. |
| `user.bootstrap`: `invalid mnemonic` | The words fail the BIP-39 checksum. | Check the words. |
| `user.bootstrap`: `key excludes generate and passphrase` | The call names `-key` with `-generate` or a passphrase. | Name one mode. |
| `user.bootstrap`: `no signing scheme available for key secp256k1:<hex>: …` | No signer holds the key that `-key` names. | Open the signer's binding as the manager, then claim again. |
| any operation: `denied` | The gate refuses the operation: a session without a token sent an operation outside `gate.tokenless`, or the list of the node's state in `gate.states` does not name it. | Authenticate with a token, or wait for the state that lists the operation ([Node Policies](node-policies.md#the-gate)). |
| `user.join`: `unknown identity`, `zero identity` or `cannot join self` | `node` does not resolve, resolves to the anonymous identity, or names this node. | Name a node of the swarm. |
| `user.join`: `route not found` | The new node knows no route to the carrier, and found none through `nearby` within 3 seconds. | Open a link from the carrier with `nodes.new_link` ([The route between the nodes](#the-route-between-the-nodes)). |
| `user.join`: `request expired` | The user did not answer within the hour. | Call `user.join` again. |
| `user.join`: `identity expelled from swarm` or `too many open join requests` | The carrier refuses the join. | Join through another member, or ask the user. |
| `user.answer_request`: `no power` | The caller may not approve the request, may not choose the user key, or named `-as node` for a join, an expel request or an app request of level `user`. | Answer a join with the user's token, or with the manager's token on its node, and with the user key. |
| `user.answer_request`: `invalid signer: want node or user` | `-as` names neither key. | Name `-as node`, `-as user`, or leave it out. |
| `user.answer_request`: `joiner has not signed its membership` | The new node has not signed the proposal yet. | Wait for the new node, or have it call `user.join` again. |
| `user.answer_request`: `node is already a swarm member` | The new node holds a Membership in force, and a second adds nothing. | Decline the request. The node can join again once its Membership expires, 365 days after its join request was filed. An expelled node never joins again. |
| `user.answer_request`: `request expired` | The request's hour has passed. | The new node calls `user.join` again. |
