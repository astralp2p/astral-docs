# auth

The `auth` protocol manages capability grants between identities. An issuer
grants a subject a set of `mod.auth.permit`s in a `mod.auth.contract`,
signed by both parties as a `mod.auth.signed_contract`. The node indexes
such contracts and consults them, alongside locally registered handlers,
when authorizing typed actions (`mod.auth.action` and its concrete subtypes).

[`auth.sign_contract`](ops/auth.sign_contract.md) signs a contract presented on
the stream with the private keys of both parties held by the node, for a local
caller that may sign as both of its parties. The node indexes every
validly signed `mod.auth.signed_contract` in its local repository itself; no
operation indexes a contract on request.

## Authority in a swarm

On a node with a swarm, a contract carries authority only when both its issuer
and its subject signed it. A contract with a missing or invalid signature of
either grants nothing, whatever its permits say, and a contract with the
issuer's signature alone never counts. SwarmState holds the signature of each
party apart from the contract
([user, Two signatures](../user/README.md#two-signatures)).

The node authorizes an action for an actor by walking issuers from the actor.
Each hop asks, in this order:

* the veto: an identity the node vetoes, an expelled party among them, is
  refused whatever else it holds;
* the handlers registered for the action;
* the contracts whose subject is the hop's identity, which continue the walk at
  the contract's issuer;
* the external authority assigned to the action.

The walk has no root. No identity answers every action: the handlers
registered for an action and the external authority assigned to it decide who
holds it, and a contract chain only carries their answer down to the actor.

* A contract counts when its subject is the hop's identity, it has both
  signatures, it has not expired, and its permit matches the action and accepts
  its constraints.
* The walk continues at the contract's **issuer**: the issuer must hold the
  permit in turn, through a handler, a contract it received or the external
  authority. The walk never continues at the node that answered a request. A
  contract's `RequestID` only links the contract to the request it answers; it
  adds no authority and redirects nothing.
* Each hop that passes a permit on needs a `Delegation` of at least 1 on the
  contract that gave it, which a further hop reduces by 1. Constraints only
  narrow along the walk.
* A handler marked node-local answers only for the actor of the request itself,
  at the first hop. No contract passes a node-local handler's answer on, and no
  chain of contracts ends at one.
* A walk stops at a party that is vetoed, and at a contract that has expired.
  The expiry of a chain is the earliest expiry in it, and so expelling or
  expiring a party ends everything that passes through it.

**User powers.** Four things belong to the user. Each is decided by its
handlers alone:

* Approving a join or an expel request
  ([`mod.user.approve_join_action`](../user/types/mod.user.approve_join_action.md),
  [`mod.user.approve_expel_action`](../user/types/mod.user.approve_expel_action.md)):
  the expel handler allows the actor only when it is the user. The join handler
  allows the user, and this node when the walk allows it
  [`mod.user.manage_swarm_action`](../user/types/mod.user.manage_swarm_action.md).
  Neither handler is node-local, so a contract the user signs delegates either
  through the walk.
* Acting as the user ([`mod.auth.sudo_action`](types/mod.auth.sudo_action.md)
  with the user as `AsID`): the handler allows the actor only when it is the
  user. The handler is not node-local, so a contract the user signs delegates
  it through the walk.
* Relaying as the user: no node does. A node relays a query for a caller only
  when it issued the caller a
  [`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md)
  contract, and no node indexes one whose subject is the user
  ([App Routing, Reach](../../topics/app-routing.md#reach)).
* Administering the swarm
  ([`mod.user.admin_swarm_action`](../user/types/mod.user.admin_swarm_action.md)),
  which [`user.expel`](../user/ops/user.expel.md),
  [`user.adopt`](../user/ops/user.adopt.md) and
  [`user.introduce`](../user/ops/user.introduce.md) ask for: the handler allows
  the actor only when it is the user. The handler is not node-local, so a
  contract the user signs delegates it through the walk.

**Membership and powers.** The member permit of a Membership makes a node a
member and grants nothing beyond membership
([user, Memberships](../user/README.md#memberships)). The powers beyond it are
two permits that a Membership carries beside it, which the user key issues:
[ManageSwarm](../user/types/mod.user.manage_swarm_action.md) and
[ManageUserData](../user/types/mod.user.manage_user_data_action.md)
([user, Powers](../user/README.md#powers)). No
handler answers the Membership's permit itself. The handler of each power
action allows the user alone, and the walk grants a node the power through a
contract from the user that carries the permit. ManageUserData has a second
clause, which answers for the issuer of a contract and allows an issuer that
holds ManageSwarm, so a Membership that a manager node issues carries it too.
Whether a holder passes another action on depends on the registration of that
action's handler, as for every action. A holder grants no user power: its
contracts cover neither swarm administration, nor approving a join or an expel
request, nor acting as the user, nor relaying as the user. A ManageSwarm holder
approves a join only with its own key, for a Membership it issued. Every other
action a member takes comes from the handlers registered for that action or from
a permit it carries in a contract.

| The actor holds | Actions its handlers allow |
|-----------------|----------------------------|
| A Membership, acting as itself | [`mod.nodes.connect_action`](../nodes/types/mod.nodes.connect_action.md), [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md) |
| ManageUserData, acting as itself | [`mod.auth.see_objects_action`](types/mod.auth.see_objects_action.md) |
| ManageSwarm | [`mod.auth.admin_network_action`](types/mod.auth.admin_network_action.md), [`mod.auth.see_node_state_action`](types/mod.auth.see_node_state_action.md), [`mod.auth.use_blueprints_action`](types/mod.auth.use_blueprints_action.md), [`mod.auth.see_objects_action`](types/mod.auth.see_objects_action.md), [`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md), [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md), [`mod.services.service_discovery_action`](../services/types/mod.services.service_discovery_action.md), [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md), [`mod.apphost.approve_app_registration_action`](../apphost/types/mod.apphost.approve_app_registration_action.md), [`mod.user.approve_contract_request_action`](../user/types/mod.user.approve_contract_request_action.md) |

The two powers are independent. A node that held the former `privileged` tier
holds both now, and the claim issues both.

No request for permits may ask for the Membership's permit or a power
permit ([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md)).

**App grants** are two contracts: the approver's to the app's host, whose
permits are the requested permits, each with a `Delegation` of 1
([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md) files
every permit with `Delegation` 0), then the host's to the app. The walk from
the app passes the host, then the approver, then the approver's own issuers
until a handler or the external authority answers, so the host is in every
chain ([user, App grants](../user/README.md#app-grants)). The approver is the
node that answers with its own key, or the user when the answer is `as=user`
([`user.answer_request`](../user/ops/user.answer_request.md)): the contract's
issuer is then the user.

## Actions

An action names a capability. A permit matches an action by object type, and
an operation submits its action before it acts. Two are permit names that no
operation submits and no handler answers: a node reads their contracts to find
a host ([`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md),
[`mod.messaging.host_mailbox_action`](../messaging/types/mod.messaging.host_mailbox_action.md)).

* [`mod.auth.sudo_action`](types/mod.auth.sudo_action.md) – act as another identity
* [`mod.auth.see_objects_action`](types/mod.auth.see_objects_action.md) – read objects, their metadata, and the repository namespace
* [`mod.auth.store_objects_action`](types/mod.auth.store_objects_action.md) – write objects into the node, and change what it indexes
* [`mod.auth.serve_objects_action`](types/mod.auth.serve_objects_action.md) – stand in the node's answer path as a describer, finder, or searcher, or receive repository changes as an indexer
* [`mod.auth.admin_objects_action`](types/mod.auth.admin_objects_action.md) – change which repositories the node has
* [`mod.auth.admin_network_action`](types/mod.auth.admin_network_action.md) – read the node's network state, make it do network work, and control its links and listeners
* [`mod.auth.admin_manage_apps_action`](types/mod.auth.admin_manage_apps_action.md) – issue, list, and delete app access tokens and MCP agents, create and delete messaging participants, and set external authorizers
* [`mod.auth.configure_node_state_action`](types/mod.auth.configure_node_state_action.md) – change the node's tree and its identity aliases
* [`mod.auth.serve_apps_action`](types/mod.auth.serve_apps_action.md) – host an app handler and a service advertisement on the node
* [`mod.auth.register_signer_action`](types/mod.auth.register_signer_action.md) – claim a key on a [`crypto.register_signer`](../crypto/ops/crypto.register_signer.md) binding
* [`mod.auth.see_node_state_action`](types/mod.auth.see_node_state_action.md) – read the node's tree, directory aliases and filters, agent and participant metadata, and log stream
* [`mod.auth.use_gateway_action`](types/mod.auth.use_gateway_action.md) – register with the node's gateway, reserve a connection through it, and be forwarded by it
* [`mod.auth.use_blueprints_action`](types/mod.auth.use_blueprints_action.md) – read and register the node's blueprints

Twenty-two more are declared by the protocols that own them:
[`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md),
[`mod.user.admin_swarm_action`](../user/types/mod.user.admin_swarm_action.md),
[`mod.apphost.approve_app_registration_action`](../apphost/types/mod.apphost.approve_app_registration_action.md),
[`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md),
[`mod.user.approve_contract_request_action`](../user/types/mod.user.approve_contract_request_action.md),
[`mod.user.approve_join_action`](../user/types/mod.user.approve_join_action.md),
[`mod.user.approve_expel_action`](../user/types/mod.user.approve_expel_action.md),
[`mod.user.answer_request_action`](../user/types/mod.user.answer_request_action.md),
[`mod.user.expel_action`](../user/types/mod.user.expel_action.md),
[`mod.user.member_action`](../user/types/mod.user.member_action.md),
[`mod.user.manage_swarm_action`](../user/types/mod.user.manage_swarm_action.md) and
[`mod.user.manage_user_data_action`](../user/types/mod.user.manage_user_data_action.md)
in the [`user`](../user/README.md) protocol,
[`mod.nodes.connect_action`](../nodes/types/mod.nodes.connect_action.md) in
[`nodes`](../nodes/README.md),
[`mod.messaging.send_action`](../messaging/types/mod.messaging.send_action.md),
[`mod.messaging.receive_action`](../messaging/types/mod.messaging.receive_action.md),
[`mod.messaging.host_mailbox_action`](../messaging/types/mod.messaging.host_mailbox_action.md)
and
[`mod.messaging.read_mailbox_action`](../messaging/types/mod.messaging.read_mailbox_action.md)
in [`messaging`](../messaging/README.md),
[`mod.services.service_discovery_action`](../services/types/mod.services.service_discovery_action.md)
in [`services`](../services/README.md),
[`mod.shell.shell_action`](../shell/types/mod.shell.shell_action.md) in
[`shell`](../shell/README.md), and
[`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md),
[`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md) and
[`mod.vfs.manage_action`](../vfs/types/mod.vfs.manage_action.md) in
[`vfs`](../vfs/README.md).

Only `mod.auth.serve_objects_action`,
`mod.services.service_discovery_action`, `mod.vfs.read_action` and
`mod.vfs.write_action` evaluate a permit's `Constraints` bundle.
`mod.vfs.read_action` and `mod.vfs.write_action` read a bundle of `identity`
objects and cover exactly the VFSes it lists; a permit without constraints
covers none.
Every other action except `mod.auth.sudo_action` and `mod.shell.shell_action`
refuses a permit carrying constraints rather than granting it in full, because
an action that does not evaluate a constraint is permitted regardless of one.

[`mod.auth.sudo_action`](types/mod.auth.sudo_action.md) is the exception: a sudo
permit is always unconstrained. The action does not evaluate constraints, so a
sudo permit grants the full authority of the identity it names whatever
`Constraints` it carries, and an expiry or delegation limit on it does not narrow
what the holder may do as that identity.

[`mod.shell.shell_action`](../shell/types/mod.shell.shell_action.md) is the
other exception: a shell permit is always unconstrained. The action does not
evaluate constraints, so a shell permit admits its holder to a full session
whatever `Constraints` it carries.

[`mod.messaging.read_mailbox_action`](../messaging/types/mod.messaging.read_mailbox_action.md)
refuses every permit, constrained or not, so no contract carries it: only a
handler or the external authority asked about the actor itself grants it.
