# mod.apphost.custom_request_result

The unsigned body of the result of an app request: the host closes its
[`mod.apphost.signed_custom_request`](mod.apphost.signed_custom_request.md) with
the answer it acted on, an approval or a decline. Host signs it. Wrap it in
[`mod.apphost.signed_custom_request_result`](mod.apphost.signed_custom_request_result.md)
before storing or propagating it.

Only the request's host writes it, and only before the request's `Timeout`. It
reads the answers to the request in the order SwarmState holds them and acts on
the first one whose issuer may answer at that level now and is not expelled
([`mod.apphost.approve_custom_request_action`](mod.apphost.approve_custom_request_action.md)):
the user's, for a request of level `user`; the user's or that of a node that
holds [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md), for one
of level `manage_swarm`. Any other answer is a trace the host ignores. An
answer that reaches the host after the `Timeout` gets no result, and the app
hears `expired`. The host writes one result for a request; it looks for its own
before it signs.

The result makes the request `fulfilled`, whether it approves or declines
([`mod.user.request_status`](../../user/types/mod.user.request_status.md)). A
decline that the host acts on therefore ends the request, unlike a decline of
any other kind of request.

SwarmState admits it as not yet until the set holds the request and the answer
`AnswerID` names. It accepts it when Host is the request's FiledBy, the answer
names the request as its `RequestID`, and the answer is a
`mod.user.signed_approval` for `approved` or a `mod.user.signed_decline` for
`declined`. For a request of level `user` the answer's issuer must also be the
swarm's user. It rejects every other result. Every node checks these rules on
the entries alone, so a user-level answer made on any member node is admitted
the same way everywhere. Whether a node approver held ManageSwarm is checked by
the host when it acts on the answer, not at admission. SwarmState admits two
results for one request, since refusing the second would depend on the order
they arrive in; a reader takes the one with the lowest entry ID.

## Fields

* Host (identity) – The node that hosts the app and signs the result: the request's FiledBy.
* RequestID (object_id) – Entry ID of the `mod.apphost.signed_custom_request` it closes.
* AnswerID (object_id) – Entry ID of the `mod.user.signed_approval` or `mod.user.signed_decline` the host acted on.
* Verdict ([mod.apphost.custom_verdict](mod.apphost.custom_verdict.md)) – `approved` or `declined`, matching the type of the entry AnswerID names.

The signable text is one ASCII line:

```
<host> closes request <request id> as <verdict>
```

A missing RequestID shows as `none`, and a verdict outside the two as
`invalid`. AnswerID stays out of the text; a text signature still covers it.

## Example

```json
{
  "Type": "mod.apphost.custom_request_result",
  "Object": {
    "Host": "031b84c5567b126440995d3ed5aaba0565d71e1834604819ff9c17f5e9d5dd078f",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp",
    "AnswerID": "data1...",
    "Verdict": "approved"
  }
}
```
