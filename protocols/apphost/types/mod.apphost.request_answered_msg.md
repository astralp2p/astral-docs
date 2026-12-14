# mod.apphost.request_answered_msg

The message by which a host tells an app the outcome of an app request it filed
with [`apphost.request_approval`](../ops/apphost.request_approval.md), when the
app's stream is gone. The host sends it as the one input object of
[`apphost.request_answered`](../ops/apphost.request_answered.md), a query from
the host node to the app, and the app answers `ack`. It is never stored in
SwarmState.

The message is the caller's claim. An app that acts on the outcome checks it:
that `Result` carries a valid signature of its `Host`, that `Host` is the app's
host, and that `Result` names `RequestID` and `Answer`.

## Fields

* RequestID (object_id) – Entry ID of the app's `mod.apphost.signed_custom_request`.
* Outcome ([mod.apphost.request_outcome](mod.apphost.request_outcome.md)) – `approved`, `declined` or `expired`.
* Result ([mod.apphost.signed_custom_request_result](mod.apphost.signed_custom_request_result.md)) – The result that closed the request. Absent when the request expired.
* Answer (object) – The answer `Result` names, a `mod.user.signed_approval` or a `mod.user.signed_decline`. Absent when the request expired.

In JSON `Answer` is a nested object with its own `Type` and `Object`.

## Example

```json
{
  "Type": "mod.apphost.request_answered_msg",
  "Object": {
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp",
    "Outcome": "approved",
    "Result": {
      "CustomRequestResult": {
        "Host": "031b84c5567b126440995d3ed5aaba0565d71e1834604819ff9c17f5e9d5dd078f",
        "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp",
        "AnswerID": "data1...",
        "Verdict": "approved"
      },
      "HostSig": {"Data": "MEUCIQ...", "Scheme": "asn1"}
    },
    "Answer": {
      "Type": "mod.user.signed_approval",
      "Object": {
        "Approval": {
          "Issuer": "02c4...",
          "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
        },
        "IssuerSig": {"Data": "MEUCIQ...", "Scheme": "asn1"}
      }
    }
  }
}
```
