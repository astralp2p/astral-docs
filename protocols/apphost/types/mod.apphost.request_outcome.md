# mod.apphost.request_outcome

How an app request ended, as its host tells the app in a
[`mod.apphost.request_answered_msg`](mod.apphost.request_answered_msg.md).

The wire form is a `string8` holding the word itself. The text form is the word
verbatim; JSON encodes the type as that same string. The empty word, and any
word not listed below, is not a valid value.

## Values

| Value | Meaning |
|-------|---------|
| `approved` | The host wrote a [`mod.apphost.custom_request_result`](mod.apphost.custom_request_result.md) with the verdict `approved`. |
| `declined` | The host wrote a result with the verdict `declined`. |
| `expired` | The request's `Timeout` passed before the host wrote a result. No entry records it. |

## Example

```json
{
  "Type": "mod.apphost.request_outcome",
  "Object": "expired"
}
```
