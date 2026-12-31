# mod.shell.open_shell_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
open a shell session. A session reaches every op of the node, so the action is the widest the
node answers for one identity. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)). [`shell.shell`](../ops/shell.shell.md) submits it, once, before it accepts the query.

The action is allowed for the node's user and the node. No role passes it, and neither does the
node's manager. Any other identity is refused unless the external authority allows it.

The session runs as the caller, or as the identity `as` names when the actor may
[act as it](mod.shell.sudo_action.md). The action opens the session and does not pick that
identity.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not under a `Check`
key.

## Example

```json
{
  "Type": "mod.shell.open_shell_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
