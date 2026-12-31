# Node Setup

A new [`Node`](../core-definitions/node.md) belongs to nobody. Node setup gives
it an app that looks after it, the manager, and an owner, a
[`User`](../core-definitions/user.md). This page is the starting point: it
explains the whole path in plain words and links to the pages that hold the
details.

* [Node Policies](node-policies.md) – what is open in each state, and who
  answers the requests a node files.
* [User and Swarm](user-and-swarm.md) – what a user and a swarm are, and how a
  node is claimed or joins a swarm.
* [Setting up from a shell](#setting-up-from-a-shell) – a node with no setup
  app, set up by a person or an AI agent with `astral-query`.

## In short

1. The node starts with its own identity and no user. It is `fresh`.
2. One local app asks to become the node's manager. The node appoints it and
   is now `unclaimed`.
3. The manager claims the node for a user: it creates a new user from 24 words,
   restores a user from words the user already has, signs with a user key that a
   hardware signer holds, or joins a swarm the user already runs. The node is
   now `claimed`.
4. From then on, the user's authorization and the node's gate decide who may do
   what. Requests, such as an app that registers or a node that joins, wait in
   SwarmState for the user or a node that auth allows to answer them.

## A new node

The first start gives the node a key pair, and so an
[`Identity`](../core-definitions/identity.md) of its own. Nothing else is in
place: no user, no manager, no apps. The node can link to other nodes and can
host apps, but nobody speaks for it.

The node does not invent an owner. An owner is a person, and a person proves
ownership by holding a key the node cannot produce on its own. Until the user
signs a contract that names the node, the node only knows that it is waiting
for someone.

## Three states

A node is always in one of three states.
[`user.info`](../protocols/user/ops/user.info.md) reports the state and the
manager to any session the gate lets through.

```text
                          user.adopt
     ┌────────────────────────────────────────────────────┐
     │       appoint a manager                claim       ▼
   fresh  ─────────────────────►  unclaimed  ───────►  claimed
                                     ▲                    │
                                     └────────────────────┘
                                   contract expires, at the
                                   next start, or the user
                                   expels the node
```

* `fresh` – no manager, and no user has ever owned the node.
* `unclaimed` – no user owns the node right now, but it has a manager, or a
  user owned it before.
* `claimed` – a user owns the node: it holds an active contract the user
  signed.

The user can claim a `fresh` node too, through a member, with
[`user.adopt`](../protocols/user/ops/user.adopt.md): the node runs the join that
the member invites it to, and needs no manager for it. A running node keeps an
expired contract, and is `claimed`, until it restarts.
[User State](user-state.md#a-node-and-its-user) draws `claimed` in more detail:
the powers of the node, a membership past its expiry, and an expulsion.

A node never goes back to `fresh`. A node whose contract expired, once it
restarts, or whose user expelled it, is `unclaimed`, so the first local app that
comes along cannot make itself the manager of a node that already had an owner.
The node records at `/mod/user/config/owned` that it was owned, and expiry and
expulsion do not clear the record. Starting over means removing the node's data
directory, which also gives the node a new identity ([Node Exposure,
Reset](node-exposure.md#reset)).

[sys, Node states](../protocols/sys/README.md#node-states) defines the
states.

## The manager

The manager is an [`App`](../core-definitions/app.md), for example the setup
or settings app a distribution ships. It exists because an unclaimed node has
no user to speak for it, and some app has to claim it: only a local app with a
token can call the claim operations on a node nobody owns. The manager is that
app.

### Appointing the manager

The app calls
[`sys.register_manager`](../protocols/sys/ops/sys.register_manager.md)
on a `fresh` node, from a local session. It sends one
[`mod.sys.register_manager_request`](../protocols/sys/types/mod.sys.register_manager_request.md):
its name, and the clauses it asks for in a contract from the node, which pass
the clause check of [apphost, Clauses](../protocols/apphost/README.md#clauses).
A clause names an action, and the node issues the contract. A clause grants what a chain
root of the node answers: reads and writes of the node's own VFSes, and, once the node is claimed,
reads of objects and of any VFS. A clause also grants what an active contract to the node carries with a `Delegation` of 1 or more.
The manager acts through its
[appointed powers](../protocols/sys/README.md#manager) and the hosted identity role, and
sends `ContractPermits` empty.
The request leaves `Policies` empty: the manager answers no question for the
node, and the node ignores a `Policies` field that a request names.

```shellsession
$ echo '{"Type":"mod.sys.register_manager_request","Object":{"Name":"setup","ContractPermits":[]}}' \
    | astral-query sys.register_manager -in json -out json
{"Type":"apphost.access_token","Object":{"Identity":"03864ef0...","Token":"k7m2q5x9r3v4n8p1","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
```

The node then:

1. checks the request: valid clauses;
2. creates the app identity as `apphost.register` does, with no registration
   request: a fresh node has no user and no swarm to file one in, and is its
   own authority, so it signs the manager's contract itself;
3. records the manager at `/mod/sys/manager`, and answers the manager's
   access token.

The node is now `unclaimed`. If a step before 3 fails, the node stays `fresh`
and the app can try again. Of two apps that ask at once, one is appointed and
the other is answered `node is not fresh`.

The appointment is first come, first served. Any local program, or any page in
a local browser, can appoint itself the manager of a `fresh` node, so a
distribution appoints its manager before it starts anything else.

### What the manager may do

* Claim the node for the user with its own token
  ([User and Swarm, Claiming a node](user-and-swarm.md#claiming-a-node)), and
  open a binding for the user's key, such as a Coldcard's, while the node is
  unclaimed.
* Change any tree value: the manager holds
  [`mod.tree.write_action`](../protocols/tree/types/mod.tree.write_action.md),
  also after the claim, and sets aliases with
  [`mod.dir.set_alias_action`](../protocols/dir/types/mod.dir.set_alias_action.md).
* Serve operations on the `unclaimed` node, since the default gate admits
  `apphost.bind` and `apphost.register_handler` there.

The manager answers no request by its role. A join is answered by the user, or
by a carrier that holds the swarm manager role for a join it issued, and an app
registration by the user or a node that holds the role with
`user.answer_request`, or by the host itself, with no answer, when
`register_auto_approve` is on. No node approves the registration of another
host on its own
([Node Policies, Answering requests](node-policies.md#answering-requests)).

A node has at most one manager. No operation removes or replaces it, and the
claim keeps it.

## Claiming

Claiming makes a user the node's owner. The user signs a contract that says
"this node acts for me", and the node signs it too. There are four ways in:

* **A new user.** The node generates 24 words, the user writes them down, and
  the same words claim the node.
* **An existing user.** The user types the words they already have.
* **A key on a signer.** The user's key stays on a hardware signer, such as a
  Coldcard, and signs the claim there.
* **An existing swarm.** The node asks a member of the swarm to carry it in, and
  the user approves on a node that can sign with the user key, or a carrier that
  holds the swarm manager role approves with its own key a join for no power or for
  the swarm trusted member role. No words are typed on the new node.

The first three run as one call,
[`user.bootstrap`](../protocols/user/ops/user.bootstrap.md), which answers an
access token for the user. Whoever made the call, the manager in a
distribution, now holds the user's credential. The fourth is
[`user.join`](../protocols/user/ops/user.join.md), and the user answers the
request with
[`user.answer_request`](../protocols/user/ops/user.answer_request.md). A node
claimed with words the user already has holds its own contract alone, and a
swarm that already runs does not know it
([User and Swarm, Replacing a node](user-and-swarm.md#replacing-a-node)).
[User and Swarm](user-and-swarm.md) explains what a user and a swarm are, and
shows each way with commands. A swarm made before the change to SwarmState is
claimed again
([User and Swarm, Swarms made before SwarmState](user-and-swarm.md#swarms-made-before-swarmstate)).

## What guards the node

Two things decide what reaches the node:

* **The gate** decides which operations are open at all, by whether the caller
  has a token and what state the node is in. A caller without a token only
  reaches the node itself, never an app on it, and only a few operations. A
  `fresh` node opens only `.spec`, the manager appointment and `user.info`.
* **Authorization** decides what a caller may do with an operation the gate
  admits, and who may answer a request: an app that registers, a node that
  joins. A request waits in SwarmState until the user or a node that auth
  allows answers it, or until its hour ends. The node asks no delegate.

[Node Policies](node-policies.md) describes both, and
[Session Identity](session-identity.md) describes what a session is.

## Two kinds of node

The same node software serves two very different situations, and the
configuration chooses between them.

* **A distribution** – a phone, a desktop install, a device. The default
  configuration leaves one clear path: appoint the manager, then let the
  manager claim. A `fresh` node opens nothing else, and an app that registers
  on an `unclaimed` node is declined until the node is claimed.
* **A test or development node.** A test that only needs a claimed node should
  not have to bring up a manager first. Its configuration opens every
  operation on a `fresh` node and lets a session without a token claim. It
  turns `register_auto_approve` on, so each node approves the registrations it
  files, before the claim and after it.

[Node Policies, Distribution and test configuration](node-policies.md#distribution-and-test-configuration)
shows both configurations.

## After the claim

* Each operation checks whether the caller is authorized. The user and the
  user's other nodes are authorized for the swarm's own operations, such as
  `user.info`. An app of the swarm reads `user.info` too. Other identities need a contract.
* A caller without a token reaches only `.spec`, app registration, the manager
  appointment and `user.info`. The node is not `fresh`, so the appointment
  answers `node is not fresh`, and app registration files a request that
  waits for an approval ([Node Policies](node-policies.md#answering-requests)).
* The manager stays, and it may still change the node's tree.
* The contract `user.bootstrap` signs expires after 365 days. An expired or
  expelled node is `unclaimed` again, and it can be claimed again
  ([User and Swarm, Losing the owner](user-and-swarm.md#losing-the-owner)).

## Setting up from a shell

A node with no setup app, such as a server or a node an AI agent installs, is
set up with [`astral-query`](../tools/astral-query.md). The shell takes the
manager's place: it appoints a manager that answers nothing, and claims with
that manager's token. Every command runs on the node's host.

### Before the first start

On a `fresh` node any local program, or any page in a local browser, can
appoint itself the manager. A node whose host runs other programs or a browser
closes that window before its first start: `apphost.yaml` gives the node a
token, and the `tokenless` list leaves out the appointment, so only a session
that can read the file appoints the manager.

```shellsession
$ umask 077
$ mkdir -p ~/.config/astrald
$ NODE_TOKEN=$(head -c 24 /dev/urandom | od -An -tx1 | tr -d ' \n')
$ printf 'tokens:\n  "%s": localnode\ngate:\n  tokenless: [.spec, user.info]\n' "$NODE_TOKEN" \
    > ~/.config/astrald/apphost.yaml
```

With `-root <dir>` the file is `<dir>/config/apphost.yaml`. The file names
only `tokens` and `gate.tokenless`; every other key keeps its default. Under
this list a session without a token reaches `.spec` and `user.info` alone, in
every state, and an app registers only with a token. Without this file, run
the appointment as the first command after the node starts.

### Steps

1. Start the node and wait until it answers. `user.info` answers a session
   without a token in every state and reports the state.

   ```shellsession
   $ astral-query user.info -out json
   {"Type":"mod.user.info","Object":{"NodeAlias":"","UserAlias":"","ContractID":null,"Contract":null,"State":"fresh","Manager":null}}
   ```

2. Appoint the manager. The request leaves `Policies` out. Run it with the
   node's token when `apphost.yaml` sets one, and without a token otherwise.

   ```shellsession
   $ export ASTRALD_APPHOST_TOKEN=$NODE_TOKEN
   $ echo '{"Type":"mod.sys.register_manager_request","Object":{"Name":"cli-setup","ContractPermits":[]}}' \
       | astral-query sys.register_manager -in json -out json
   {"Type":"apphost.access_token","Object":{"Identity":"03864ef0...","Token":"k7m2q5x9r3v4n8p1","ExpiresAt":"2036-05-25T12:00:00+02:00"}}
   ```

3. Claim the node with the manager's token: new words, the user's words, or a
   key that a signer holds
   ([User and Swarm, Claiming a node](user-and-swarm.md#claiming-a-node)).
   The claim answers the user's token. A node that is to join a swarm runs
   `user.join -node <carrier>` instead, and the user answers the request on
   another node ([User and Swarm, Joining a swarm](user-and-swarm.md#joining-a-swarm)).

   ```shellsession
   $ export ASTRALD_APPHOST_TOKEN=k7m2q5x9r3v4n8p1
   $ astral-query user.derive_identity -generate true -out json
   {"Type":"mod.user.derive_identity_result","Object":{"Identity":"02e96bd9...","Mnemonic":"penalty stadium garlic ... rifle fitness garage"}}
   $ echo '{"Type":"string16","Object":"penalty stadium garlic ... rifle fitness garage"}' \
       | astral-query user.bootstrap -in json -out json
   {"Type":"mod.user.bootstrap_result","Object":{"Identity":"02e96bd9...","Mnemonic":"","Token":"b9c2e1a3d4f5867a"}}
   ```

4. Check the claim: `user.info` reports `"State":"claimed"`.

The words are the user's only backup besides the copy the node keeps, which
`user.mnemonic` reads back to the user or the manager. A person writes them
down; an agent that sets up a node hands them to its operator and keeps no
copy. Words typed on a command line enter the shell history: a careful shell
reads them into a variable, or writes them to a file it deletes after the
claim.

### Giving an agent access

An agent that uses a claimed node needs its own token. It registers as an app
with [`apphost.register`](../protocols/apphost/ops/apphost.register.md), and the
call waits until the user approves it.

```shellsession
$ echo '{"Type":"mod.apphost.register_request","Object":{"Name":"agent"}}' \
    | astral-query apphost.register -in json -out json
```

Meanwhile, in another session, the user finds the request with
[`user.swarm_requests`](../protocols/user/ops/user.swarm_requests.md) and
approves it with [`user.answer_request`](../protocols/user/ops/user.answer_request.md):

```shellsession
$ export ASTRALD_APPHOST_TOKEN=b9c2e1a3d4f5867a
$ astral-query user.swarm_requests -out json
$ astral-query user.answer_request -id data1... -answer approve -as user -out json
```

The registration then answers the agent's identity and token:

```json
{"Type":"apphost.access_token","Object":{"Identity":"02f40933...","Token":"h4d8s2w6y1b9t3n7","ExpiresAt":"2036-11-06T00:49:56Z"}}
```

The agent's token reaches `.spec`, `apphost.whoami` and the operations every
identity may call. A further action is one the agent asks the swarm for
with [`apphost.request_contract`](../protocols/apphost/ops/apphost.request_contract.md).
The agent never needs the user's token, the manager's token or the words.

### Discovering operations

`.spec` lists the node's operations to every session, in every state:
`astral-query localnode:.spec -out json`. The list names what the node serves,
not what the gate admits for the caller: an operation the gate refuses answers
`denied`.

[Node Exposure](node-exposure.md) lists every surface a node opens before and
after the claim.
