# apphost.request_outcome

Re-attach to an app request that the calling app filed with [`apphost.request_approval`](apphost.request_approval.md), and wait for its outcome. Used by an app that disconnected before the outcome, or that did not ack it, including after a restart of the app or of this node.

The caller must be the app the request names as `App`. Any other caller is answered `not permitted`. The operation answers at any time: before the request's `Timeout`, after it, and after this node delivered the outcome.

The operation streams as `apphost.request_approval` does from the answers on: each answer to the request that SwarmState holds, then the outcome. The outcome is the request's result, a [`mod.apphost.signed_custom_request_result`](../types/mod.apphost.signed_custom_request_result.md), or an `error_message` reading `request expired` when the `Timeout` passed with no result. While the request is open, the operation waits for the outcome while the caller stays connected. The caller answers the outcome with an `ack`, and this node counts it delivered on that `ack`.

## Arguments

* id (object_id.sha256, required) – The request's entry ID, as `apphost.request_approval` sent it.
* in (string8) – Input format.
* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object reading `not permitted` if the caller is not the app the request names.
* An `error_message` object if SwarmState holds no app request with this ID.
* Otherwise, any number of the answers `mod.user.signed_approval` and `mod.user.signed_decline`, followed by one of:
  * A `mod.apphost.signed_custom_request_result` object, the result that closes the request.
  * An `error_message` object reading `request expired` if the request's `Timeout` passed with no result.

The caller answers either with an `ack`.

## Examples

```shellsession
$ astral-query apphost.request_outcome -id data1... -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"02c4...","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
{"Type":"mod.apphost.signed_custom_request_result","Object":{"CustomRequestResult":{"Host":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1...","AnswerID":"data1...","Verdict":"declined"},"HostSig":{"Data":"MEUCIQ...","Scheme":"asn1"}}}
```
