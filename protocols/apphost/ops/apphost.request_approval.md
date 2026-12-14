# apphost.request_approval

Ask the swarm for a yes or no for the calling app. Used by an app that this node hosts and that needs the user, or a node that holds [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md), to approve something only the app understands. This node files an app request, a [`mod.apphost.signed_custom_request`](../types/mod.apphost.signed_custom_request.md), in SwarmState, streams its answers while the caller stays connected, and ends with its outcome. When the caller is gone by then, this node calls the app back ([`apphost.request_answered`](apphost.request_answered.md)). [apphost, App requests](../README.md#app-requests) draws the flow.

The caller must be an app this node hosts: the subject of an active [hosted_app contract](../types/mod.apphost.hosted_app_action.md) that this node issued. Any other caller is answered `not permitted`. Asking needs no permit.

The operation answers a query of origin `network` with `origin not allowed: network`. A query from a web page, one that carries a web origin, is answered `origin not allowed: <origin>`: an app request records no origin, so its approver cannot tell a page from the app.

A node without a user has no SwarmState and answers an `error_message`. The default gate refuses the operation on an `unclaimed` or a `fresh` node first, and from a session without a token ([Gate](../README.md#gate)).

`approver` names who may answer: `user` for the user alone, with the user key, or `manage_swarm` for the user or a node that holds ManageSwarm ([`mod.apphost.approver_level`](../types/mod.apphost.approver_level.md)). Any other value is answered `invalid approver: want user or manage_swarm`. `display_text` is the one line the approver reads; without it the approver sees only the app's identity and the size and hash of the payload ([`mod.apphost.custom_request`](../types/mod.apphost.custom_request.md)). After accepting the query, the operation reads the payload as one `blob`, then an `eos`. It checks the request before it files anything: a `display_text` of at most 120 printable ASCII bytes, a payload of at most 1024 bytes, and a `timeout` above 0 and at most 1 hour. A request that breaks one is answered an `error_message`, and nothing is filed.

The node re-attaches instead of filing again when it filed an open app request for the same app with the same `approver`, `display_text` and payload, and SwarmState holds no result of it. Otherwise it caps the open app requests it filed, apart from its contract requests. A request that would pass a cap is not filed and is answered `too many open app requests`:

* at most 4 open app requests for one app;
* at most 16 open app requests for the node.

The node files the request signed with its node key, naming the app as `App`, with a `Timeout` `timeout` after `FiledAt`. It sends the request's entry ID, then each answer to the request as SwarmState receives it, a `mod.user.signed_approval` or a `mod.user.signed_decline`, and waits while the caller stays connected. It ends with the outcome:

* the request's result, a [`mod.apphost.signed_custom_request_result`](../types/mod.apphost.signed_custom_request_result.md), approved or declined. Only an answer whose issuer may answer at the request's level ends the request; any other answer is a trace ([`mod.apphost.custom_request_result`](../types/mod.apphost.custom_request_result.md)).
* an `error_message` reading `request expired`, when the `Timeout` passes before this node writes a result. An answer that reaches this node after the `Timeout` gets no result.

The caller answers the outcome with an `ack` within 5 seconds. This node counts the outcome delivered only on that `ack`. Without it, or when the caller disconnects before the outcome, this node delivers the outcome with [`apphost.request_answered`](apphost.request_answered.md) until the app acks it, and [`apphost.request_outcome`](apphost.request_outcome.md) re-attaches to the request by its entry ID. The app counts each outcome once by its `RequestID`: it may hear one more than once.

## Arguments

* approver (string8, required) – `user` or `manage_swarm`: who may answer.
* display_text (string8) – The one line the approver reads: at most 120 printable ASCII bytes. Defaults to none.
* timeout (duration) – How long the request stays answerable: above 0 and at most 1 hour. Defaults to 1 hour.
* in (string8) – Input format.
* out (string8) – Output format.

The payload travels as the channel's one input `blob`, ended by `eos`. A `blob` is an untyped object, so the `json` format cannot carry it; send the input in the `text` format, where a `blob` is `#[]:` followed by its Base64 payload. A channel that closes before the `eos` arrives receives no answer, and nothing is filed.

## Returned objects

The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query arrived over a link, or `origin not allowed: <origin>` if it carries a web origin.
* An `error_message` object reading `not permitted` if the caller is not an app this node hosts.
* An `error_message` object reading `this node has no user` if this node has no user, or no user has claimed it.
* An `error_message` object reading `invalid approver: want user or manage_swarm` if `approver` is neither level.
* An `error_message` object if the input is not one `blob` then `eos`, or if `display_text`, the payload or `timeout` breaks its bound. Nothing is filed.
* An `error_message` object reading `too many open app requests` if a new request would pass a cap. Nothing is filed.
* An `error_message` object if the request cannot be filed.
* Otherwise, an `object_id.sha256` object, the request's entry ID, followed by any number of the answers `mod.user.signed_approval` and `mod.user.signed_decline`, followed by one of:
  * A `mod.apphost.signed_custom_request_result` object, the result that closes the request.
  * An `error_message` object reading `request expired` if the request's `Timeout` passed with no result.

The caller answers either with an `ack`. The operation accepts the query before it files, so a refused request receives an `error_message` rather than a rejection.

## Examples

A request the user approves:

```shellsession
$ printf '%s\n%s\n' '#[]:AAECAwQFBgcICQoLDA0ODw==' '#[eos]' | astral-query apphost.request_approval -approver user -display_text 'Let notes share the shopping list with the family?' -in text -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"mod.user.signed_approval","Object":{"Approval":{"Issuer":"02c4...","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"mod.apphost.signed_custom_request_result","Object":{"CustomRequestResult":{"Host":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1...","AnswerID":"data1...","Verdict":"approved"},"HostSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
```

A request that no one answers in time:

```shellsession
$ printf '%s\n%s\n' '#[]:AAECAwQFBgcICQoLDA0ODw==' '#[eos]' | astral-query apphost.request_approval -approver manage_swarm -timeout 10m -in text -out json
{"Type":"object_id.sha256","Object":"data1..."}
{"Type":"error_message","Object":"request expired"}
```
