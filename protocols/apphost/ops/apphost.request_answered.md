# apphost.request_answered

Tell an app the outcome of an app request it filed with [`apphost.request_approval`](apphost.request_approval.md). The app serves this operation, not the node: the app's host queries `astral://<app>:apphost.request_answered`, as the host node, when the app's stream is gone before the app acked the outcome. An app that files app requests registers a handler for it with [`apphost.register_handler`](apphost.register_handler.md).

The host sends one [`mod.apphost.request_answered_msg`](../types/mod.apphost.request_answered_msg.md) as the query's input and waits 5 seconds for the app's `ack`. It counts the outcome delivered only on that `ack`, so delivery is at least once: the app counts each outcome once by its `RequestID`. An app that cannot act on the outcome yet answers nothing, and the host delivers it again later. The message is the caller's claim: an app that acts on it checks that `Result` carries a valid signature of its host.

The host delivers each outcome of a request it filed and that no stream of the app holds, until the app acks it ([apphost, App requests](../README.md#app-requests)):

* It tries again 5 seconds, 15 seconds and 60 seconds after a failed delivery, then every 5 minutes, and at once when the app registers a handler or binds a session.
* It delivers `expired` once the request's `Timeout` passes with no result. No SwarmState entry records it.
* It stops 24 hours after the request's `Timeout`. [`apphost.request_outcome`](apphost.request_outcome.md) still answers after that.
* After a restart it delivers the outcome of every request it filed within those 24 hours and has not delivered: the result when SwarmState holds one, `expired` for a request whose `Timeout` has passed, and it waits for the outcome of a request still open.

The host keeps the deliveries in its own database, never in SwarmState.

## Arguments

* (stream) – One `mod.apphost.request_answered_msg`.

## Returned objects

The app answers with:
* An `ack` once it has taken the outcome.
* Nothing, or any other object, when it has not. The host delivers the outcome again later.

## Examples

The host's query, as an app sees it:

```text
astral://<app>:apphost.request_answered
<- {"Type":"mod.apphost.request_answered_msg","Object":{"RequestID":"data1...","Outcome":"approved","Result":{...},"Answer":{"Type":"mod.user.signed_approval","Object":{...}}}}
-> {"Type":"ack","Object":null}
```
