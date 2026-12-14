# apphost.request_contract

Ask the swarm for permits for the calling app. Used by an app that this node hosts and that needs an action its hosted_app contract does not give it. The permits arrive as a chain of two contracts: one to this node, and one from this node to the app. The operation answers the contract from this node to the app.

The caller must be an app this node hosts: the subject of an active [hosted_app contract](../types/mod.apphost.hosted_app_action.md) that this node issued. Any other caller is answered `not permitted`. The requester is the identity of the caller. Asking needs no permit.

The operation answers a query of origin `network` with `origin not allowed: network`. A query from a web page, one that carries a web origin, is answered `origin not allowed: <origin>`: a contract request records no origin, so its approver cannot tell a page from the app.

A node without a user has no SwarmState and answers an `error_message`. The default gate refuses the operation on an `unclaimed` or a `fresh` node first.

After accepting the query, the operation reads
[`mod.auth.permit`](../../auth/types/mod.auth.permit.md) objects from the
channel until an `eos`. Each permit carries its constraints. The operation sets the `Delegation` of each permit to zero, since the app's contract carries its permits undelegable. It then checks every permit before it files anything:

* A permit with no action, an unknown action, or constraints that the action refuses is answered `invalid permit: <action>: <detail>`, or `invalid permit: missing action`.
* A permit that carries constraints for an action that evaluates none is answered `invalid permit: <action>: constraints the action ignores`.
* A permit for an action that no request may ask for is answered `action not requestable: <action>`. These are [`mod.auth.sudo_action`](../../auth/types/mod.auth.sudo_action.md), [`mod.apphost.hosted_app_action`](../types/mod.apphost.hosted_app_action.md), `mod.user.member_action`, [`mod.user.manage_swarm_action`](../../user/types/mod.user.manage_swarm_action.md), [`mod.user.manage_user_data_action`](../../user/types/mod.user.manage_user_data_action.md), `mod.user.admin_swarm_action`, `mod.user.approve_join_action`, `mod.user.approve_expel_action`, [`mod.user.adopt_node_action`](../../user/types/mod.user.adopt_node_action.md), `mod.shell.shell_action`, `mod.auth.configure_node_state_action`, `mod.auth.admin_manage_apps_action`, `mod.vfs.manage_action`, `mod.auth.store_objects_action`, `mod.auth.admin_objects_action`, `mod.auth.serve_apps_action`, [`mod.nodes.connect_action`](../../nodes/types/mod.nodes.connect_action.md), `mod.apphost.approve_app_registration_action`, `mod.user.approve_contract_request_action` and [`mod.apphost.approve_custom_request_action`](../types/mod.apphost.approve_custom_request_action.md).

When a live chain covers the permits, the operation answers it at once, with no request: a contract from this node to the app that holds each permit and names a request as its `RequestID`, whose parent link is active too. The parent link is a contract to this node, from the user or a swarm member, that names the same request. A node that holds [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md) needs no parent link: it heads the chain of a link it issues, such as the direct link that the user's approval of a request this node filed writes ([`user.answer_request`](../../user/ops/user.answer_request.md)).

Otherwise the node files a
[`mod.user.signed_contract_request`](../../user/types/mod.user.signed_contract_request.md)
in SwarmState: filed and signed by this node, naming the app as `Identity`, carrying the permits, with a `Timeout` 1 hour after `FiledAt`. The node re-attaches instead of filing again when it filed an open request for the same app with the same set of permits, in any order, and SwarmState holds no result of it.

The node caps the open requests it filed: those whose `Timeout` has not passed, answered or not. A request that would pass a cap is not filed and is answered `too many open contract requests`:

* at most 4 open requests for one app;
* at most 16 open requests for the node.

After filing, the operation sends the request's entry ID and waits while the caller stays connected. It sends each answer to the request as SwarmState receives it, and ends with the result: a contract that has the app as `Subject` and names the request as `RequestID`, the link from this node to the app. A decline of the request is an answer, and it does not end the wait: only the result, or the request's `Timeout`, ends it. A caller that disconnects calls again with the same permits: the operation answers the same request, then the outcome as soon as there is one. An outcome reached while nobody waits stays in SwarmState, and the next call answers it at once while the chain is live.

The default gate refuses a session without a token before routing, and
refuses every session on a `fresh` or `unclaimed` node
([Gate](../README.md#gate)).

## Arguments

* in (string8) – Input format.
* out (string8) – Output format.

The permits travel as the channel's input objects, ended by `eos`. A channel
that closes before the `eos` arrives receives no answer, and nothing is filed.

## Returned objects

The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query
  arrived over a link, or `origin not allowed: <origin>` if it carries a web origin.
* An `error_message` object reading `not permitted` if the caller is not an app this node hosts.
* An `error_message` object reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` object reading `unexpected object: <type>` if an input
  object is neither a `mod.auth.permit` nor an `eos`.
* An `error_message` object reading `no permits asked` if no permit arrives
  before the `eos`.
* An `error_message` object reading `invalid permit: <action>: <detail>`, or
  `invalid permit: missing action`, or `action not requestable: <action>`, if a permit fails the check. Nothing is
  filed.
* An `error_message` object reading `too many open contract requests` if a new
  request would pass a cap. Nothing is filed.
* An `error_message` object if the request cannot be filed.
* A `mod.auth.signed_contract` object, the live chain's contract from this node to the app, when a live chain covers the permits.
* Otherwise, an `object_id.sha256` object, the request's entry ID, followed by any number of the answers `mod.user.signed_approval`, `mod.user.signed_decline`, `mod.user.signed_contract_proposal` and `mod.user.contract_signature`, followed by one of:
  * A `mod.auth.signed_contract` object, the contract that has the app as
    `Subject` and names the request.
  * An `error_message` object reading `request expired` if the
    request's `Timeout` passed with no result.

The operation accepts the query before it files, so a refused request receives
an `error_message` rather than a rejection.

## Examples

Discovery of one service, with the chain live:

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.permit","Object":{"Action":"mod.services.service_discovery_action","Constraints":[{"Type":"mod.services.discovery_scope","Object":{"Rules":[{"Services":["bitcoin-wallet"],"Nodes":[]}]}}],"Delegation":0}}' '{"Type":"eos","Object":""}' | astral-query apphost.request_contract -in json -out json
{"Type":"mod.auth.signed_contract","Object":{"Contract":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","Subject":"03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6","Permits":[{"Action":"mod.services.service_discovery_action","Constraints":[{"Type":"mod.services.discovery_scope","Object":{"Rules":[{"Services":["bitcoin-wallet"],"Nodes":[]}]}}],"Delegation":0}],"ExpiresAt":"2027-05-27T12:00:00+02:00","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"},"SubjectSig":{"Data":"MEQCIA...","Scheme":"asn1"}}}
```

A request that is declined and not answered again:

```shellsession
$ printf '%s\n' '{"Type":"mod.auth.permit","Object":{"Action":"mod.auth.see_objects_action"}}' '{"Type":"eos","Object":""}' | astral-query apphost.request_contract -in json -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"error_message","Object":"request expired"}
```
