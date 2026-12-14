# mod.apphost.signed_custom_request_result

A [`mod.apphost.custom_request_result`](mod.apphost.custom_request_result.md)
body paired with the host's signature. It is the stored and propagated form of
the result of an app request, a SwarmState entry, and makes the request
`fulfilled`.

The host streams it to the app at the end of
[`apphost.request_approval`](../ops/apphost.request_approval.md) and
[`apphost.request_outcome`](../ops/apphost.request_outcome.md), and sends it in a
[`mod.apphost.request_answered_msg`](mod.apphost.request_answered_msg.md) when it
calls the app back.

## Fields

* CustomRequestResult ([mod.apphost.custom_request_result](mod.apphost.custom_request_result.md)) – The embedded unsigned result body.
* HostSig ([mod.crypto.signature](../../user/types/mod.crypto.signature.md)) – Signature produced with Host's private key over the result body.

## Example

```json
{
  "Type": "mod.apphost.signed_custom_request_result",
  "Object": {
    "CustomRequestResult": {
      "Host": "031b84c5567b126440995d3ed5aaba0565d71e1834604819ff9c17f5e9d5dd078f",
      "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp",
      "AnswerID": "data1...",
      "Verdict": "approved"
    },
    "HostSig": {
      "Data": "MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=",
      "Scheme": "asn1"
    }
  }
}
```
