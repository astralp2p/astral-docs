# auth

The `auth` protocol decides who may hold a role or take an action on a node. An issuer
grants a subject [`clauses`](types/mod.auth.clause.md) in a
[`mod.auth.contract`](types/mod.auth.contract.md), signed by both parties as a
[`mod.auth.signed_contract`](types/mod.auth.signed_contract.md). The node indexes such
contracts and consults them, alongside the authorizers of its modules, when it authorizes
a role or an action.

[`auth.sign_contract`](ops/auth.sign_contract.md) signs a contract presented on
the stream with the private keys of both parties held by the node, for a local
caller that may sign as both of its parties. It refuses a contract whose clauses break the rule
of [Kinds of type](#kinds-of-type) before it signs. The node indexes every
validly signed `mod.auth.signed_contract` in its local repository itself; no
operation indexes a contract on request.

[`auth.authorize`](ops/auth.authorize.md) answers whether an identity may take an action on this
node, for the user, the node and the apps it hosts.

An external authorizer is assigned with [`auth.set_authorizer`](ops/auth.set_authorizer.md), or
beside others with [`auth.add_authorizer`](ops/auth.add_authorizer.md),
listed with [`auth.list_authorizers`](ops/auth.list_authorizers.md) as
[`mod.auth.authorizer_assignment`](types/mod.auth.authorizer_assignment.md) objects, and removed
with [`auth.remove_authorizer`](ops/auth.remove_authorizer.md). All four ask
[`mod.auth.manage_authorizer_action`](types/mod.auth.manage_authorizer_action.md).

## Kinds of type

Every role and every action embeds [`mod.auth.check`](types/mod.auth.check.md): the nonce of
the question and the actor it is about. A type is a role or an action.

| Kind | In a clause | Who passes it |
|------|-------------|---------------|
| Role | Yes, at `Delegation` 0 | An authorizer of its module, or a contract that names it |
| Action | Yes | The authorizers of its module for the direct caller, the [external authority](#external-authority), or a contract whose walk reaches a [chain root](#chain-roots) or an issuer the external authority allows |

* A **role** is a state an identity holds. It names no object it acts on. An app never
  requests a role.
* An **action** is asked by an operation and answered by authorizers. Every registered action
  type may be a clause. A clause grants only when the walk reaches a chain root, or an issuer that
  the external authority allows the action.

A clause that names a bare
[`mod.auth.role_check`](types/mod.auth.role_check.md), a type that is neither a role nor an action, or a role at a `Delegation` above 0 is refused when a
contract is validated, when it is indexed and when [`auth.sign_contract`](ops/auth.sign_contract.md)
is asked to sign it. An app's contract request refuses every role. A clause that carries
constraints its type does not evaluate is refused too ([Constraints](#constraints)).

A contract with a clause of a type the node does not know, or with a constraint of such a type, is
indexed and grants nothing. It counts once an app registers the type.
[`auth.sign_contract`](ops/auth.sign_contract.md) refuses to sign one until then.

### Actions of an app

An app defines an action of its own by registering a blueprint that has a field named `Check` of type
[`mod.auth.check`](types/mod.auth.check.md)
([`objects.register_blueprint`](../objects/ops/objects.register_blueprint.md)).

* The node has no authorizer for such an action. The [external authority](#external-authority)
  assigned to its type decides it, for the caller and for the issuers of contracts.
* A type that has no such field is not an action, and the node refuses it. No app defines a role.
* The app asks the node with [`auth.authorize`](ops/auth.authorize.md) whether an identity may take
  the action.
* A blueprint lives in the memory of the node. The app registers it again after the node restarts.
* An app asks its host for such an action with
  [`apphost.request_contract`](../apphost/ops/apphost.request_contract.md). The host issues the
  contract itself once the external authority allows it ([App grants](#app-grants)). No contract
  request is filed, and no approver answers.
* In JSON the check stands under the key `Check`. An action compiled into the node carries the fields
  of the check directly in `Object`.

## Roles

An identity holds a role in one of two ways: an authorizer of the node passes it, or a
contract carries a clause that names it. A role clause is never delegable, so a contract
grants a role to its subject alone, and its issuer must hold the role itself.

| Role | Object type | Passed by an authorizer for |
|------|-------------|-----------------------------|
| [Swarm manager](../user/types/mod.user.swarm_manager_role.md) | `mod.user.swarm_manager_role` | the user |
| [Swarm trusted member](../user/types/mod.user.swarm_trusted_member_role.md) | `mod.user.swarm_trusted_member_role` | the user; a swarm manager |
| [Swarm member](../user/types/mod.user.swarm_member_role.md) | `mod.user.swarm_member_role` | the user; the node; a swarm trusted member |
| [Hosted identity](../apphost/types/mod.apphost.hosted_identity_role.md) | `mod.apphost.hosted_identity_role` | the node; a swarm member |
| [Hosted mailbox](../messaging/types/mod.messaging.hosted_mailbox_role.md) | `mod.messaging.hosted_mailbox_role` | the node |
| [VFS owner](../vfs/types/mod.vfs.owner_role.md) | `mod.vfs.owner_role` | an identity that has one or more VFSes on this node, or holds the hosted identity role, for the direct caller only |

A role answers for the roles below it: a swarm manager is a swarm trusted member, and a
swarm trusted member is a swarm member. The user passes all three.

A role is marked a **chain root** or it is not. The swarm trusted member role and the VFS owner
role are chain roots; no other role is. One row that is not a role is a chain root too: the user's
row for `mod.vfs.write_action` ([Chain roots](#chain-roots)).

A role backs actions. The authorizer of such an action passes an actor that holds the role,
within an optional limit. It asks the role through a
[`mod.auth.role_check`](types/mod.auth.role_check.md) that names the action.

| Role | Backs |
|------|-------|
| Swarm manager | `user.adopt_node_action`, never with `mod.user.swarm_manager_role` among its `Powers`<br>`user.approve_contract_request_action`, `apphost.approve_app_registration_action`<br>`services.discover_service_action`<br>`tree.read_action`, `dir.list_aliases_action`, `dir.apply_filters_action`, `log.listen_action`<br>`mcp.see_agent_action`, `messaging.see_mailbox_action`<br>`nodes.see_links_action`, `nodes.see_sessions_action`, `nat.see_holes_action`<br>`kcp.see_endpoint_ports_action`, `ip.see_addresses_action`, `nearby.see_nearby_action` |
| Swarm trusted member, a chain root | `objects.read_object_action`, `objects.search_object_action`, `vfs.read_action` on any VFS |
| Swarm member | `user.see_swarm_action`<br>`nodes.resolve_endpoints_action`, `nodes.migrate_session_action`<br>`nat.traverse_action`, `kcp.manage_endpoint_port_action` |
| Hosted identity | `apphost.register_handler_action`, `services.advertise_service_action`<br>`objects.read_blueprint_action`, `objects.register_blueprint_action`<br>`objects.register_describer_action`, `objects.register_finder_action`, `objects.register_searcher_action`, `indexing.register_indexer_action`<br>`auth.ask_authorization_action`<br>asked directly by [`apphost.request_contract`](../apphost/ops/apphost.request_contract.md) and [`apphost.raise_app_request`](../apphost/ops/apphost.raise_app_request.md) |
| Hosted mailbox | asked directly by `messaging.send_message`, `messaging.list_messages`, `messaging.read_messages`, `messaging.wait` and `messaging.archive`, for the actor's own mailbox |
| VFS owner, a chain root | `vfs.read_action` and `vfs.write_action` on each of the actor's own VFSes, whatever its name |

The manager does not expel: only the user does. An identity acts as itself; no role is asked
for that. The sys manager also acts as the node for a local query, through a row of the sys
module, and no contract grants that.

## Authority

The node authorizes a role or an action for an actor by walking issuers from the actor.
Each hop asks, in this order:

* the veto: an identity the node vetoes, an expelled party among them, is
  refused whatever else it holds;
* the authorizers registered for the type;
* the contracts whose subject is the hop's identity, which continue the walk at
  the contract's issuer;
* the [external authority](#external-authority) assigned to the type: for an action at every hop,
  for a role at hop 0 only, and never for a [reserved type](#reserved-types).

The walk counts the hops below the identity it asks: 0 for the actor of the question, 1 for the
first issuer, and so on. Every authorizer sees that count. A question that an authorizer asks of a
role, to answer an action, starts a new walk at 0. A row that binds to a local query tests the
origin of the query that started the walk, so it holds at every hop of that walk.

When the asked type is an action, only a [chain root](#chain-roots) or the external authority
answers for an issuer. A contract chain carries an action down to the actor from an issuer that one
of them answers for, and from no other.

* The anonymous identity, the zero identity that `anyone` and the empty name resolve to, is
  refused. It is not a party.
* A contract counts when its subject is the hop's identity, it has both
  signatures, it has not expired, and its clause matches the type and accepts
  its constraints.
* The walk continues at the contract's **issuer**: the issuer must hold the
  type in turn, through an authorizer or a contract it received. The walk never continues at the node that answered a request. A
  contract's `RequestID` only links the contract to the request it answers; it
  adds no authority and redirects nothing.
* Each hop that passes a clause on needs a `Delegation` of at least 1 on the
  contract that gave it, which a further hop reduces by 1. Constraints only
  narrow along the walk.
* A role clause has `Delegation` 0, so a role comes from the issuer's own authorizer, never
  from a chain. The rows of the role vouch for it at any hop, as they do for the actor.
  An action asked of an issuer ends at a chain root or at the external authority, or the clause
  grants nothing.
* A walk stops at a party that is vetoed, and at a contract that has expired.
  The expiry of a chain is the earliest expiry in it, and so expelling or
  expiring a party ends everything that rests on it. A contract further down the chain still grants
  what the external authority allows its own issuer: an app whose approver is expelled keeps an action
  while the external authority allows it to the app's host.

An authorizer tests only what its own module knows. A module registers its authorizers when
it loads, and the auth module collects them. A type with no authorizer is refused unless the
external authority passes it for the actor, or for the issuer of a contract that leads to the actor.

**Authorizers that ask a role.** The authorizer of a derived action asks the role that backs
it, for the actor of the action. The authorizers of
`mod.objects.read_object_action`, `mod.objects.search_object_action` and `mod.vfs.read_action`
ask the swarm trusted member role, and those of `mod.vfs.read_action` and `mod.vfs.write_action`
ask the VFS owner role: both are chain roots, so a contract may carry these actions from an
issuer that holds the role, and the chain ends when the issuer loses it. The user's row for
`mod.vfs.write_action` asks no role and is a chain root itself.

**An unclaimed node** has no user. The node identity and the manager appointed through
[`sys.register_manager`](../sys/ops/sys.register_manager.md) act, each through its own rows.

**Local queries.** Some rows pass an actor only for a query that originates on this node. The
action table marks them *local*. A query over a link and a query from an MCP agent never
pass them.

### External authority

The external authority of a type is every external authorizer assigned to it, for one actor
or for every actor
([`mod.auth.manage_authorizer_action`](types/mod.auth.manage_authorizer_action.md)). Actions that no
module answers, such as `mod.messaging.send_message_action`, are decided by it.

* It is asked last at each hop, about the identity of that hop.
* A yes about an identity also lets that identity lend the action by contract. The authority does not
  learn who the actor of the walk is.
* It answers a role for the actor of the question alone. A role question that a row asks about an
  issuer is a fresh walk, and there the authority assigned to that role is asked.
* Assignments for one actor replace the assignments for every actor, for that actor. At a hop that
  actor is the issuer.
* The node asks all authorizers of a hop at the same time, and one yes is enough. The first yes ends
  the wait. An error, a timeout or another answer is a no.
* A walk that finds no yes asks one question after another, each for up to its timeout. It asks once
  about each issuer, and once more for each different set of constraints that leads to it. It puts at
  most 32 questions that are refused about issuers, and then asks about the actor alone.
* An `astral://` authority is not asked while it is itself the actor or an issuer the walk passed, so
  no authority approves itself, not by a yes about another identity either.
* The node asks it nothing, about a role either, when it decides whether an approver roots the clauses
  of a contract request ([App grants](#app-grants)).
* The node asks it whether it may issue a contract for an [action of an app](#actions-of-an-app), with
  a [`mod.auth.issue_question`](types/mod.auth.issue_question.md) that names the app and the clause. An
  `astral://` authority is not asked about a contract it is a party to.

The question is the action itself, with the identity of the hop as its `ActorID`. When clauses of an
[action of an app](#actions-of-an-app) on the way carry constraints, the question is a
[`mod.auth.constrained_action`](types/mod.auth.constrained_action.md) that holds the action and those
constraints. An authorizer allows it only when it accepts every constraint, and refuses a question of
a type it does not know. The posted JSON names the type in `Type`.

An authorizer answers from its own rules. One that calls [`auth.authorize`](ops/auth.authorize.md)
about the same action to find its answer makes the node ask it again, until the timeout ends the
question.

### Reserved types

These types are powers of the user. The node never asks an external authority about them, for any
actor, so only their authorizers and, for the role, a contract pass them:

| Type | Power |
|------|-------|
| [`mod.shell.sudo_action`](../shell/types/mod.shell.sudo_action.md) | act, and sign, as another identity |
| [`mod.user.expel_node_action`](../user/types/mod.user.expel_node_action.md) | expel a node from the swarm |
| [`mod.user.adopt_node_action`](../user/types/mod.user.adopt_node_action.md) | bring a node into the swarm |
| [`mod.user.introduce_node_action`](../user/types/mod.user.introduce_node_action.md) | make two members exchange memberships |
| [`mod.user.swarm_manager_role`](../user/types/mod.user.swarm_manager_role.md) | count as a swarm manager |

[`auth.set_authorizer`](ops/auth.set_authorizer.md) refuses an assignment that names a reserved
type. The node starts without one that `auth.yaml` names or that an earlier version saved, and logs
it. A saved one stays listed until [`auth.remove_authorizer`](ops/auth.remove_authorizer.md) removes
it, and it is never asked.

### Chain roots

A chain root answers for a contract's issuer when the asked type is an action. Two roles and one
row are chain roots. Every other row answers for the direct caller alone:

* A `Func` row, such as the user, the node and the sys manager, answers an action at hop 0 only.
  It answers a role at any hop.
* A `Delegable` row answers an action at any hop. There is one: the user's row for
  `mod.vfs.write_action`. It passes the user and no other issuer.
* A row that asks a role, which passes an actor that holds the role within an optional limit,
  answers an action at hop 1 or more only when the role is a chain root. The limit runs first, and
  the role is asked about the issuer. Such a row answers a role at any hop.
* The external authority answers an action at any hop, and is not called a chain root: which issuers
  it answers for is its own rule ([External authority](#external-authority)).

| Chain root | Roots | Held by |
|------------|-------|---------|
| [`mod.user.swarm_trusted_member_role`](../user/types/mod.user.swarm_trusted_member_role.md) | `objects.read_object_action`, `objects.search_object_action`, `vfs.read_action` on any VFS | the user, through its row for the role; a swarm trusted member; a swarm manager |
| [`mod.vfs.owner_role`](../vfs/types/mod.vfs.owner_role.md) | `vfs.read_action` and `vfs.write_action` on the issuer's own VFSes | an identity that has one or more VFSes on this node, or holds the hosted identity role, asked at hop 0 |
| the user's row for [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) | `vfs.write_action` on any VFS | the user |

The swarm manager role is not a chain root: a manager's rows pass its own actions and no
contract passes them on. The user may root a contract for an object read or a VFS read,
through the trusted member role, and for a write of any VFS, through its own row. A VFS owner may lend
a read or a write of its own VFSes. For any other action a contract grants only what the external
authority allows its issuer. The other rows of
the user, and those of the node, the sys manager, a swarm manager, a hosted identity and a swarm
member, answer for the direct caller alone. A clause for `mod.crypto.register_signer_action`,
for `mod.services.discover_service_action`, for `mod.user.adopt_node_action` or for
`mod.tree.write_action` therefore grants nothing while no external authority is assigned to the type,
and one for a [reserved type](#reserved-types) grants nothing ever. A clause for `mod.vfs.write_action` grants nothing
when its chain of contracts reaches neither the user, nor the owner of the VFS, nor an issuer the
external authority allows. Such a clause may stand in a contract, and it has no effect.

Role contracts need no chain root: a swarm Membership, a promotion, an app's hosting contract and
a mailbox's hosting contract carry a role at `Delegation` 0, and the issuer's own rows for the role
vouch for it ([Roles](#roles)).

## Swarm membership

A node is a swarm member through a **Membership**: a contract from the user to the node that
carries the clause [`mod.user.swarm_member_role`](../user/types/mod.user.swarm_member_role.md),
and one more clause for the highest power the user gives the node; the lower roles follow from it. A power is a role that answers for
the member role: `mod.user.swarm_trusted_member_role` or `mod.user.swarm_manager_role`
([user, Memberships](../user/README.md#memberships)). Every clause has `Delegation` 0 and no
constraints. A swarm manager adopts nodes, but never with `mod.user.swarm_manager_role` among
the `Powers`: only the user makes a manager.

## App grants

An app holds [`mod.apphost.hosted_identity_role`](../apphost/types/mod.apphost.hosted_identity_role.md)
through the contract its host issues when it mints the app. The contract carries that role
clause and nothing else, apart from the manager's, which also carries the clauses of its ContractPermits, and the host is its issuer. A messaging participant holds
[`mod.messaging.hosted_mailbox_role`](../messaging/types/mod.messaging.hosted_mailbox_role.md)
through the contract the host issues for its mailbox.

An app asks for more with [`apphost.request_contract`](../apphost/ops/apphost.request_contract.md),
and may ask for an action only. A grant is two contracts: the approver's to the
app's host, whose clauses are the requested clauses, each with a `Delegation` of 1, then the
host's to the app. The walk from the app passes the host, then the approver, then the
approver's own issuers until a chain root answers, so the host is in
every chain ([user, App grants](../user/README.md#app-grants)). The approver must root every
clause itself: a clause that no chain root answers for the approver is never approved, and a yes of
the external authority does not count. The approver is the node that
answers with its own key, or the user when the answer is `as=user`
([`user.answer_request`](../user/ops/user.answer_request.md)): the contract's issuer is then
the user.

A grant of an [action of an app](#actions-of-an-app) is one contract, from the host to the app. The
host issues it with no approver, once the external authority of the action allows the issue
([`mod.auth.issue_question`](types/mod.auth.issue_question.md)). The contract grants the action while
the external authority also allows the host to take it.

## Constraints

Only three of the action types compiled into the node evaluate a clause's `Constraints` bundle:

* `mod.vfs.read_action` and `mod.vfs.write_action` read a bundle of `identity` and
  [`mod.vfs.ref`](../vfs/types/mod.vfs.ref.md) objects. An `identity` covers every VFS of that
  identity, and a `mod.vfs.ref` covers the one VFS of its `VFS` and `Name`. A clause without
  constraints covers none.
* `mod.services.discover_service_action` reads exactly one
  [`mod.services.discovery_scope`](../services/types/mod.services.discovery_scope.md).

Every other action compiled into the node takes no constraints, and so does a role clause. A clause
that carries constraints its type does not evaluate is refused rather than granted in full.

A clause for an [action of an app](#actions-of-an-app) may carry constraints of any type the node
knows. The node carries them and the external authority judges them: the node collects the bundles
of every clause on the way and sends them with the question
([`mod.auth.constrained_action`](types/mod.auth.constrained_action.md)). A clause with a constraint
of a type the node does not know grants nothing, whatever action it names. The node keeps the bytes
of that constraint, so the signatures of the contract still verify, but it has no JSON form for it.

## Actions

An operation asks one action before it acts. The tables list every action, with its object
type, its arguments and who passes it. *User* is the node's user, *node* is the node identity,
*sys manager* is the manager appointed through `sys.register_manager`, and the role names are
those of [Roles](#roles); a role is also passed by the roles that answer for it. *Local* marks
a query that originates on this node; it binds only to the identity written right before it.
Every row of *Passed by* answers for the direct caller. Only the entries that name a [chain
root](#chain-roots) also answer for the issuer of a contract. An
[external authority](#external-authority) may pass every action that is not
[reserved](#reserved-types), for both.

### auth, shell, crypto

| Object type | Arguments | Allows the identity to | Passed by |
|-------------|-----------|------------------------|-----------|
| [`mod.auth.manage_authorizer_action`](types/mod.auth.manage_authorizer_action.md) | `Action`, `TargetID` | set, add, list and remove external authorizers. `TargetID` is the actor an authorizer answers for; nil is every actor | user, node, sys manager (local) |
| [`mod.auth.ask_authorization_action`](types/mod.auth.ask_authorization_action.md) | — | ask the node with [`auth.authorize`](ops/auth.authorize.md) whether an identity may take an action | user, node, hosted identity |
| [`mod.crypto.register_signer_action`](../crypto/types/mod.crypto.register_signer_action.md) | `Key` | claim a key on a [`crypto.register_signer`](../crypto/ops/crypto.register_signer.md) binding | user; sys manager while the node is unclaimed. The node is refused. No chain root answers it, so a contract grants only what the external authority allows its issuer |
| [`mod.auth.use_gateway_action`](types/mod.auth.use_gateway_action.md) | | use the node's gateway service | every actor while the gateway is enabled |
| [`mod.shell.open_shell_action`](../shell/types/mod.shell.open_shell_action.md) | | open a shell session that reaches every op | user, node |
| [`mod.shell.sudo_action`](../shell/types/mod.shell.sudo_action.md) | `AsID` | act as `AsID`: shell with `as`, sign with its key, sign a contract as issuer or subject | `AsID` itself; sys manager (local) when `AsID` is the node |

### objects, indexing, fs, vfs

| Object type | Arguments | Allows the identity to | Passed by |
|-------------|-----------|------------------------|-----------|
| [`mod.objects.read_object_action`](../objects/types/mod.objects.read_object_action.md) | `ObjectID`, `Repo` | read, load and probe an object | user, node, swarm trusted member (chain root), a VFS identity for an object any of its VFSes holds |
| [`mod.objects.search_object_action`](../objects/types/mod.objects.search_object_action.md) | `ObjectID`, `Repo` | learn where objects are: contains, find, describe, search, scan | as `read_object_action` |
| [`mod.objects.list_repositories_action`](../objects/types/mod.objects.list_repositories_action.md) | | list repositories | user, node |
| [`mod.objects.store_object_action`](../objects/types/mod.objects.store_object_action.md) | `Repo` | create and store objects | user, node; no app |
| [`mod.objects.delete_object_action`](../objects/types/mod.objects.delete_object_action.md) | `ObjectID`, `Repo` | delete an object and purge a repository | user, node |
| [`mod.objects.manage_repository_action`](../objects/types/mod.objects.manage_repository_action.md) | `Repo` | add a memory repository and remove a repository | user, node |
| [`mod.objects.read_blueprint_action`](../objects/types/mod.objects.read_blueprint_action.md) | `Type` | list and get blueprints | user, node, hosted identity |
| [`mod.objects.register_blueprint_action`](../objects/types/mod.objects.register_blueprint_action.md) | | register a blueprint | user, node, hosted identity |
| [`mod.objects.register_describer_action`](../objects/types/mod.objects.register_describer_action.md) | | register a describer | user, node, hosted identity |
| [`mod.objects.register_finder_action`](../objects/types/mod.objects.register_finder_action.md) | | register a finder | user, node, hosted identity |
| [`mod.objects.register_searcher_action`](../objects/types/mod.objects.register_searcher_action.md) | | register a searcher | user, node, hosted identity |
| [`mod.indexing.register_indexer_action`](../indexing/types/mod.indexing.register_indexer_action.md) | | register an indexer and subscribe to it | user, node, hosted identity |
| [`mod.indexing.manage_indexing_action`](../indexing/types/mod.indexing.manage_indexing_action.md) | `Repo` | enable indexing of a repository and unregister another identity's indexer | user, node |
| [`mod.fs.attach_path_action`](../fs/types/mod.fs.attach_path_action.md) | `Repo`, `Path` | expose a host path as a repository or a watch | user, node |
| [`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md) | `VFSID`, `Name`, `Path` | list, stat, read and watch on a VFS | user, node, sys manager, VFS owner (chain root; its own VFSes), swarm trusted member (chain root; any VFS) |
| [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) | `VFSID`, `Name`, `Path` | write, mkdir, move, remove, touch and chtimes on a VFS | user (chain root; any VFS), node, VFS owner (chain root; its own VFSes) |
| [`mod.vfs.manage_action`](../vfs/types/mod.vfs.manage_action.md) | `VFSID`, `Name` | list volumes, create a VFS, and set the limits of an identity | user, node, sys manager |

### tree, dir, log, mcp

| Object type | Arguments | Allows the identity to | Passed by |
|-------------|-----------|------------------------|-----------|
| [`mod.tree.read_action`](../tree/types/mod.tree.read_action.md) | `Path` | get and list config tree nodes | user, node, swarm manager |
| [`mod.tree.write_action`](../tree/types/mod.tree.write_action.md) | `Path` | set and delete config tree nodes | user, node, sys manager |
| [`mod.dir.list_aliases_action`](../dir/types/mod.dir.list_aliases_action.md) | | read the whole alias map | user, node, swarm manager |
| [`mod.dir.apply_filters_action`](../dir/types/mod.dir.apply_filters_action.md) | | list identity filters and apply them | user, node, swarm manager |
| [`mod.dir.set_alias_action`](../dir/types/mod.dir.set_alias_action.md) | | set an alias | user, node, sys manager |
| [`mod.log.listen_action`](../log/types/mod.log.listen_action.md) | | follow the node log | user, node, swarm manager |
| [`mod.mcp.see_agent_action`](../mcp/types/mod.mcp.see_agent_action.md) | `AgentID` | read one MCP agent | user, node, swarm manager; the op refuses a query over a link |
| [`mod.mcp.manage_agent_action`](../mcp/types/mod.mcp.manage_agent_action.md) | `AgentID` | create, list and delete MCP agents | user, node, sys manager (local) |

### user and swarm

| Object type | Arguments | Allows the identity to | Passed by |
|-------------|-----------|------------------------|-----------|
| [`mod.user.claim_node_action`](../user/types/mod.user.claim_node_action.md) | | give an unclaimed node its user: bootstrap, local join | node, sys manager (local) |
| [`mod.user.adopt_node_action`](../user/types/mod.user.adopt_node_action.md) | `NodeID`, `Powers` | sign a swarm membership contract with a node. `Powers` lists role types | user, swarm manager, never with `mod.user.swarm_manager_role` among the `Powers` |
| [`mod.user.expel_node_action`](../user/types/mod.user.expel_node_action.md) | `SubjectID` | sign an expulsion from the swarm. Needs the user key | user |
| [`mod.user.introduce_node_action`](../user/types/mod.user.introduce_node_action.md) | `SubjectID` | make this node and another member exchange memberships | user |
| [`mod.user.file_expel_request_action`](../user/types/mod.user.file_expel_request_action.md) | `SubjectID` | file a request to expel an identity | user, node, sys manager |
| [`mod.user.answer_request_action`](../user/types/mod.user.answer_request_action.md) | `RequestID` | answer a pending swarm request on this node | user (local), node (local), sys manager (local) |
| [`mod.user.approve_contract_request_action`](../user/types/mod.user.approve_contract_request_action.md) | `RequestID` | approve a contract request of a hosted app. Asked of the signer | swarm manager, when the request is one it may approve |
| [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md) | `EntryID` | read swarm state: info, members, requests, expulsions, siblings, app hosts; follow and sync SwarmState | swarm member |
| [`mod.user.manage_mnemonic_action`](../user/types/mod.user.manage_mnemonic_action.md) | | read and forget the user mnemonic | user (local), sys manager (local) |

### apphost, services, messaging

| Object type | Arguments | Allows the identity to | Passed by |
|-------------|-----------|------------------------|-----------|
| [`mod.apphost.register_handler_action`](../apphost/types/mod.apphost.register_handler_action.md) | | register a handler for queries addressed to itself | user, hosted identity |
| [`mod.apphost.manage_handler_action`](../apphost/types/mod.apphost.manage_handler_action.md) | | bind a handler of another identity | user, node, sys manager (local) |
| [`mod.apphost.cancel_query_action`](../apphost/types/mod.apphost.cancel_query_action.md) | `QueryID` | cancel a query of another identity | user, node, sys manager (local) |
| [`mod.apphost.manage_token_action`](../apphost/types/mod.apphost.manage_token_action.md) | `IdentityID` | create, list and delete access tokens of any identity | user, node, sys manager (local) |
| [`mod.apphost.hold_object_action`](../apphost/types/mod.apphost.hold_object_action.md) | `ObjectID` | pin an object against removal | user, node; no app |
| [`mod.apphost.approve_app_registration_action`](../apphost/types/mod.apphost.approve_app_registration_action.md) | `RequestID` | approve an app registration request, so the host mints the app. Asked of the signer | swarm manager; the node for a request it filed while `register_auto_approve` is on |
| [`mod.services.advertise_service_action`](../services/types/mod.services.advertise_service_action.md) | `Service` | advertise itself as a provider of a service | user, hosted identity |
| [`mod.services.discover_service_action`](../services/types/mod.services.discover_service_action.md) | `Service`, `NodeID` | see service offerings that are not open | user, swarm manager. No chain root answers it, so a contract grants only what the external authority allows its issuer |
| [`mod.messaging.see_mailbox_action`](../messaging/types/mod.messaging.see_mailbox_action.md) | `MailboxID` | read the record of one mailbox | user, node, swarm manager; the op refuses a query over a link and a query from an MCP agent |
| [`mod.messaging.manage_mailbox_action`](../messaging/types/mod.messaging.manage_mailbox_action.md) | `MailboxID` | create and delete mailboxes | user, node, sys manager (local) |
| [`mod.messaging.send_message_action`](../messaging/types/mod.messaging.send_message_action.md) | `ToID` | send a message to another participant. Asked of the sender | external authority only |
| [`mod.messaging.receive_message_action`](../messaging/types/mod.messaging.receive_message_action.md) | `FromID` | take a message from another participant. Asked of the recipient | external authority only |
| [`mod.messaging.read_mailbox_action`](../messaging/types/mod.messaging.read_mailbox_action.md) | `MailboxID` | list and read the mailbox of another identity | external authority only |

### nodes, nat, kcp, tcp, ip, nearby

| Object type | Arguments | Allows the identity to | Passed by |
|-------------|-----------|------------------------|-----------|
| [`mod.nodes.resolve_endpoints_action`](../nodes/types/mod.nodes.resolve_endpoints_action.md) | | resolve this node's endpoints | swarm member |
| [`mod.nodes.manage_endpoints_action`](../nodes/types/mod.nodes.manage_endpoints_action.md) | | add an endpoint of a node | user, node |
| [`mod.nodes.see_links_action`](../nodes/types/mod.nodes.see_links_action.md) | | list links | user, node, swarm manager |
| [`mod.nodes.manage_links_action`](../nodes/types/mod.nodes.manage_links_action.md) | | open and close links | user, node |
| [`mod.nodes.see_sessions_action`](../nodes/types/mod.nodes.see_sessions_action.md) | | list sessions | user, node, swarm manager |
| [`mod.nodes.manage_sessions_action`](../nodes/types/mod.nodes.manage_sessions_action.md) | | start a session migration | user, node |
| [`mod.nodes.migrate_session_action`](../nodes/types/mod.nodes.migrate_session_action.md) | | answer a session migration its peer started | swarm member |
| [`mod.nat.traverse_action`](../nat/types/mod.nat.traverse_action.md) | | take part in NAT traversal with this node: punch, reflect UDP, consume a hole as responder | swarm member |
| [`mod.nat.punch_action`](../nat/types/mod.nat.punch_action.md) | | make this node punch a hole to a peer and consume it as initiator | user, node |
| [`mod.nat.see_holes_action`](../nat/types/mod.nat.see_holes_action.md) | | list holes | user, node, swarm manager |
| [`mod.nat.configure_nat_action`](../nat/types/mod.nat.configure_nat_action.md) | | enable and disable NAT traversal | user, node |
| [`mod.kcp.manage_endpoint_port_action`](../kcp/types/mod.kcp.manage_endpoint_port_action.md) | | open and close ephemeral KCP listeners and map endpoint ports during traversal | swarm member |
| [`mod.kcp.see_endpoint_ports_action`](../kcp/types/mod.kcp.see_endpoint_ports_action.md) | | list endpoint port mappings | user, node, swarm manager |
| [`mod.tcp.manage_listener_action`](../tcp/types/mod.tcp.manage_listener_action.md) | | open and close ephemeral TCP listeners | user, node |
| [`mod.ip.see_addresses_action`](../ip/types/mod.ip.see_addresses_action.md) | | see local addresses, the default gateway and public IP candidates | user, node, swarm manager |
| [`mod.nearby.see_nearby_action`](../nearby/types/mod.nearby.see_nearby_action.md) | | list nodes seen nearby | user, node, swarm manager |
| [`mod.nearby.broadcast_action`](../nearby/types/mod.nearby.broadcast_action.md) | | make this node scan and broadcast its presence | user, node |
