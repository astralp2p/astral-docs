# messaging.send_message

Send a message as the caller. The node writes the outbox before delivery and
answers when the recipient's node acknowledges storage or delivery fails.

A `network` or `mcp` query is answered `origin not allowed: <origin>`. The caller
must hold [`mod.messaging.hosted_mailbox_role`](../types/mod.messaging.hosted_mailbox_role.md): this node hosts its
[mailbox](../../../topics/mailbox-hosting.md#hosting) under an active hosting
contract. A caller without the role is answered `not permitted`. Both answers come
before the request is read. Sending also requires
[`mod.messaging.send_message_action`](../types/mod.messaging.send_message_action.md) for the
recipient. No module of the node passes that action, so the external authority decides it;
a node without one refuses every send. Denial returns `unknown recipient: <to>` and writes
nothing. The recipient's node asks the other half,
[`mod.messaging.receive_message_action`](../types/mod.messaging.receive_message_action.md),
when the message arrives.

After accepting the request, the node checks hosting, recipient, body size,
and parent before writing. [Message Delivery](../../../topics/message-delivery.md)
describes routing and receipts.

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
