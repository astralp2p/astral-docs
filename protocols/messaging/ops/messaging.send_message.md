# messaging.send_message

Send a message as the caller. The node writes the outbox before delivery and
answers when the recipient's node acknowledges storage or delivery fails.

After accepting the request, the node checks hosting, recipient, body size,
and parent before writing. [Message Delivery](../../../topics/message-delivery.md)
describes routing and receipts.

## Authorization

Asks [`mod.messaging.hosted_mailbox_role`](../types/mod.messaging.hosted_mailbox_role.md)`{}` for the caller, before it reads the request. If no row passes, it returns `error_message` `not permitted`. After the request arrives, asks [`mod.messaging.send_message_action`](../types/mod.messaging.send_message_action.md)`{ToID}` for the caller, naming the recipient, before it writes the outbox row. If no row passes, it returns `error_message` `unknown recipient: <to>` and writes nothing; a node without an external authority refuses every send. The recipient's node then asks [`mod.messaging.receive_message_action`](../types/mod.messaging.receive_message_action.md)`{FromID}` for the recipient, naming the sender, when the message arrives. If no row passes there, the operation returns `error_message` `delivery failed: the recipient does not take messages from you`. Before it asks the role, the operation answers `not permitted` unless this node hosts the caller's [mailbox](../../../topics/mailbox-hosting.md#hosting) under an active hosting contract it issued. A `network` or `mcp` query is answered `origin not allowed: <origin>`. Both answers come before the request is read.

**[`mod.messaging.hosted_mailbox_role`](../types/mod.messaging.hosted_mailbox_role.md)**

| Module | Who passes? |
|--------|-------------|
| messaging | `actor == Node` |

A contract whose clause names the role passes its subject when the contract's issuer passes a row.

**[`mod.messaging.send_message_action`](../types/mod.messaging.send_message_action.md)**

| Module | Who passes? |
|--------|-------------|
| — | external authority only |

**[`mod.messaging.receive_message_action`](../types/mod.messaging.receive_message_action.md)**

| Module | Who passes? |
|--------|-------------|
| — | external authority only |

## Arguments

* (stream) – One [`messaging.send_message_request`](../types/messaging.send_message_request.md).

## Returned objects

A successful send returns a [`messaging.message_id`](../types/messaging.message_id.md),
shared by the outbox and inbox copies. Failures return `error_message`:

| Error | Condition |
| --- | --- |
| `not a messaging participant` | Hosting ended after acceptance or before the outbox write. |
| `unexpected object: <type>` | Wrong input object type. |
| `unknown recipient: <to>` | Unresolved or zero recipient, or denied send. |
| `content is over <n> bytes` | Body exceeds `max_payload_bytes` (65536 by default). |
| `cannot answer a message you do not hold` | Parent absent from both caller's boxes. |

These failures write no outbox row. Invalid input streams and storage failures
also return `error_message`.

After the outbox write, a delivery error reads `delivery failed: <cause>`:

| Cause | Outbox effect |
| --- | --- |
| `the recipient does not take messages from you` | Receive denied with `not admitted`, or code 5 from an older node; `FailedAt` and `Err` set. |
| `the recipient took nothing; they may not exist, or their node may be unreachable` | No route or hosted recipient; `FailedAt` set, no `Err`. |
| `the message did not leave this node: <reason>` | Delivery write failed; `FailedAt` set. |
| `the recipient's node refused it: <words>` | Remote `error_message`; `FailedAt` and `Err` set. |
| `the message left and nothing came back: <reason>` | Outcome unknown; no delivery stamp. |

The last case includes timeout, connection loss, and an unexpected answer
(`answered <type>`). The recipient may have stored the message.
[Delivery errors](../../../topics/message-delivery.md#delivery) lists the
recipient's validation failures.

## Examples

```shellsession
$ echo '{"Type":"messaging.send_message_request","Object":{"To":"scout","Content":"the index is rebuilt","ParentID":"0d41e6b28c5a4f9137be0a62d85c7f14"}}' \
    | astral-query messaging.send_message -in json -out json
{"Type":"messaging.message_id","Object":"7f3a1c9e5b024d6810af2e7c94b5d3a6"}
```

```shellsession
$ echo '{"Type":"messaging.send_message_request","Object":{"To":"nobody","Content":"hello","ParentID":"00000000000000000000000000000000"}}' \
    | astral-query messaging.send_message -in json -out json
{"Type":"error_message","Object":"unknown recipient: nobody"}
```
