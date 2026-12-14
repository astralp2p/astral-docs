# mod.apphost.approver_level

Who may answer an app request, a
[`mod.apphost.custom_request`](mod.apphost.custom_request.md). The app chooses
the level for each request with
[`apphost.request_approval`](../ops/apphost.request_approval.md), and the host
signs it into the request, so no one lowers it after.

The wire form is a `string8` holding the word itself. The text form is the word
verbatim; JSON encodes the type as that same string. The empty word, and any
word not listed below, is not a valid value.

## Values

| Value | Who may answer | The answer is signed with |
|-------|----------------|---------------------------|
| `user` | the user alone | the user key |
| `manage_swarm` | the user, or a node that holds [ManageSwarm](../../user/types/mod.user.manage_swarm_action.md) | the user key, or the node key of a node that holds ManageSwarm |

[`mod.apphost.approve_custom_request_action`](mod.apphost.approve_custom_request_action.md)
states the rules. There is no minimum level for an app: every app chooses
either level.

## Example

```json
{
  "Type": "mod.apphost.approver_level",
  "Object": "manage_swarm"
}
```
