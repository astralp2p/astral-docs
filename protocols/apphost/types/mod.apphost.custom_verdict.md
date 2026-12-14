# mod.apphost.custom_verdict

How a [`mod.apphost.custom_request_result`](mod.apphost.custom_request_result.md)
closes its app request: by an approval or by a decline.

The wire form is a `string8` holding the word itself. The text form is the word
verbatim; JSON encodes the type as that same string. The empty word, and any
word not listed below, is not a valid value.

## Values

| Value | The result's `AnswerID` names |
|-------|-------------------------------|
| `approved` | a [`mod.user.signed_approval`](../../user/types/mod.user.signed_approval.md) |
| `declined` | a [`mod.user.signed_decline`](../../user/types/mod.user.signed_decline.md) |

## Example

```json
{
  "Type": "mod.apphost.custom_verdict",
  "Object": "approved"
}
```
