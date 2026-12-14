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

**User powers.** Acting as the user belongs to the user
([`mod.auth.sudo_action`](types/mod.auth.sudo_action.md) with the user as
`AsID`): the handler allows the actor only when it is the user. The handler is
not node-local, so a contract the user signs delegates it through the walk. No
Membership and no management contract grants it.

No node relays as the user. A node relays only for an app it hosts: one to
which it issued a hosted_app contract
([`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md)).
That contract's rule answers only for its issuer, the host, and never lets the
app act as the host. No node indexes a hosted_app contract whose subject is
the user, the node itself or a member
([App Routing, Reach](../../topics/app-routing.md#reach)).

**Swarm administration.** The user and every node that holds
[ManageSwarm](../user/types/mod.user.manage_swarm_action.md) administer the
swarm:

* Approving a join or an expel request
  ([`mod.user.approve_join_action`](../user/types/mod.user.approve_join_action.md),
  [`mod.user.approve_expel_action`](../user/types/mod.user.approve_expel_action.md)).
* Administering the swarm
  ([`mod.user.admin_swarm_action`](../user/types/mod.user.admin_swarm_action.md)),
  which [`user.expel`](../user/ops/user.expel.md) and
  [`user.introduce`](../user/ops/user.introduce.md) ask for.

Each handler allows the user, and every node that holds ManageSwarm other than
this node: a local caller carrying no identity is routed as the node's own
identity, so this node does not hold these actions as itself through its own
ManageSwarm. None of these handlers is node-local, so a contract the user or a
holder signs delegates them through the walk. The Membership that answers a
join request, and an expulsion, carry the user key's signature (a ManageSwarm
holder's expel: pending operator decision), so a holder does not answer a join
request as itself
([user, Management contracts](../user/README.md#management-contracts)).

**The manager's answers.** A node-local handler allows the node's appointed
manager every approve action of a request kind, the join and expel ones
included, for a query that originates on the node
([sys, Manager](../sys/README.md#manager)). The manager holds them by
appointment: no contract passes them on. Its answers carry the node key or
the user key, never its own
([`user.answer_request`, Signers](../user/ops/user.answer_request.md#signers)).

**Bringing a node in.** [`user.adopt`](../user/ops/user.adopt.md) asks for
[`mod.user.adopt_node_action`](../user/types/mod.user.adopt_node_action.md),
whose handler is node-local: it allows the node itself, its manager and the
user, and no contract passes it on. On a node that holds ManageSwarm, an
adoption that the node or its manager starts gets a Membership that the node
issues and signs with its node key, with no user key
([user, Joins](../user/README.md#joins)).

**Membership and management contracts.** A Membership makes a node a member
and grants nothing beyond membership
([user, Memberships](../user/README.md#memberships)). The powers beyond it are
two management contracts from the user, or from a node that holds ManageSwarm,
to a member node: ManageSwarm and
[ManageUserData](../user/types/mod.user.manage_user_data_action.md)
([user, Management contracts](../user/README.md#management-contracts)). No
handler answers the Membership's permit or a management permit itself. The
handler of each concrete action allows the actor when it holds the contract
that action needs, and the handler's registration decides whether the holder
passes the action on, as for every handler:

| The actor holds | Actions its handlers allow |
|-----------------|----------------------------|
| A Membership, acting as itself | [`mod.nodes.connect_action`](../nodes/types/mod.nodes.connect_action.md), [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md), [`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md) of `/swarmstate` and every path under it on the node's own VFS |
| ManageUserData | [`mod.auth.see_objects_action`](types/mod.auth.see_objects_action.md) |
| ManageSwarm | [`mod.auth.admin_network_action`](types/mod.auth.admin_network_action.md), [`mod.auth.see_node_state_action`](types/mod.auth.see_node_state_action.md), [`mod.auth.use_blueprints_action`](types/mod.auth.use_blueprints_action.md), [`mod.vfs.read_action`](../vfs/types/mod.vfs.read_action.md), [`mod.vfs.write_action`](../vfs/types/mod.vfs.write_action.md), [`mod.services.service_discovery_action`](../services/types/mod.services.service_discovery_action.md), [`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md) through a contract it signs, [`mod.apphost.approve_app_registration_action`](../apphost/types/mod.apphost.approve_app_registration_action.md), [`mod.user.approve_contract_request_action`](../user/types/mod.user.approve_contract_request_action.md), [`mod.apphost.approve_custom_request_action`](../apphost/types/mod.apphost.approve_custom_request_action.md) of an app request of level `manage_swarm`, as itself, and the swarm administration above |

No request for permits may ask for the Membership's permit or a management
permit ([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md)).
Neither a Membership nor a management contract grants a user power. Every other
action a member takes comes from the handlers registered for that action or
from a permit it carries in a contract.

**App grants** are two contracts: the approver's to the app's host, whose
permits are the requested permits, each with a `Delegation` of 1
([`apphost.request_contract`](../apphost/ops/apphost.request_contract.md) files
every permit with `Delegation` 0), then the host's to the app. The walk from
the app passes the host, then the approver, then the approver's own issuers
until a handler or the external authority answers, so the host is in every
chain ([user, App grants](../user/README.md#app-grants)). The approver is the
node that answers, or the user when the answer is signed with the user key
(`as=user`). When the request is approved with the node key on the filer's own
node, and that node holds ManageSwarm, the grant is one contract: the
host's to the app, each permit at `Delegation` 0, which the host signs as both
parties. No approver's contract exists, and the host heads the chain
([`user.answer_request`](../user/ops/user.answer_request.md)).

## Actions

An action names a capability. A permit matches an action by object type, and
an operation submits its action before it acts.

* [`mod.auth.sudo_action`](types/mod.auth.sudo_action.md) – act as another identity
* [`mod.auth.see_objects_action`](types/mod.auth.see_objects_action.md) – read objects, their metadata, and the repository namespace
* [`mod.auth.store_objects_action`](types/mod.auth.store_objects_action.md) – write objects into the node, and change what it indexes
* [`mod.auth.serve_objects_action`](types/mod.auth.serve_objects_action.md) – stand in the node's answer path as a describer, finder, or searcher, or receive repository changes as an indexer
* [`mod.auth.admin_objects_action`](types/mod.auth.admin_objects_action.md) – change which repositories the node has
* [`mod.auth.admin_network_action`](types/mod.auth.admin_network_action.md) – read the node's network state, make it do network work, and control its links and listeners
* [`mod.auth.admin_manage_apps_action`](types/mod.auth.admin_manage_apps_action.md) – issue, list, and delete app access tokens and MCP agents, create and delete messaging participants, withdraw an app's hosted_app contract, and set external authorizers
* [`mod.auth.configure_node_state_action`](types/mod.auth.configure_node_state_action.md) – change the node's tree and its identity aliases
* [`mod.auth.serve_apps_action`](types/mod.auth.serve_apps_action.md) – host an app handler and a service advertisement on the node
* [`mod.auth.register_signer_action`](types/mod.auth.register_signer_action.md) – claim a key on a [`crypto.register_signer`](../crypto/ops/crypto.register_signer.md) binding
* [`mod.auth.see_node_state_action`](types/mod.auth.see_node_state_action.md) – read the node's tree, directory aliases and filters, agent and participant metadata, and log stream
* [`mod.auth.use_gateway_action`](types/mod.auth.use_gateway_action.md) – register with the node's gateway, reserve a connection through it, and be forwarded by it
* [`mod.auth.use_blueprints_action`](types/mod.auth.use_blueprints_action.md) – read and register the node's blueprints

Twenty-two more are declared by the protocols that own them:
[`mod.user.see_swarm_action`](../user/types/mod.user.see_swarm_action.md),
[`mod.user.admin_swarm_action`](../user/types/mod.user.admin_swarm_action.md),
[`mod.user.adopt_node_action`](../user/types/mod.user.adopt_node_action.md),
[`mod.user.approve_contract_request_action`](../user/types/mod.user.approve_contract_request_action.md),
[`mod.user.approve_join_action`](../user/types/mod.user.approve_join_action.md),
[`mod.user.approve_expel_action`](../user/types/mod.user.approve_expel_action.md),
[`mod.user.member_action`](../user/types/mod.user.member_action.md),
[`mod.user.manage_swarm_action`](../user/types/mod.user.manage_swarm_action.md) and
[`mod.user.manage_user_data_action`](../user/types/mod.user.manage_user_data_action.md)
in the [`user`](../user/README.md) protocol,
[`mod.apphost.approve_app_registration_action`](../apphost/types/mod.apphost.approve_app_registration_action.md),
[`mod.apphost.approve_custom_request_action`](../apphost/types/mod.apphost.approve_custom_request_action.md)
and
[`mod.apphost.hosted_app_action`](../apphost/types/mod.apphost.hosted_app_action.md)
in [`apphost`](../apphost/README.md),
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
