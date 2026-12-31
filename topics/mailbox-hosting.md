# Mailbox Hosting

A node hosts a [`messaging`](../protocols/messaging/README.md) mailbox under a
contract it issues to the mailbox identity. The mailbox's host is that
contract's issuer. Hosting, sending, receiving, and reading another mailbox are
separate permissions.

## Hosting

[`messaging.create_mailbox`](../protocols/messaging/ops/messaging.create_mailbox.md)
mints an identity, an optional alias, an apphost access token, and two signed
contracts. Both contracts have this node as issuer and the mailbox identity as
subject. Each lasts ten 365-day years and has one unconstrained role clause with
`Delegation` 0:

* [`mod.apphost.hosted_identity_role`](../protocols/apphost/types/mod.apphost.hosted_identity_role.md),
  from the mint: the node hosts the identity, and siblings route to the
  identity through it ([App Routing](app-routing.md#the-contract-a-host-issues)).
* [`mod.messaging.hosted_mailbox_role`](../protocols/messaging/types/mod.messaging.hosted_mailbox_role.md),
  the mailbox hosting contract: the node hosts the identity's mailbox.

They are two contracts, not one with two clauses, so an identity can hold a
mailbox contract from a node later than its mint. The node holds the new
identity's key and signs for both parties. The identity is a mailbox
participant, not a node user; creating the mailbox signs it no claim contract.
Neither contract grants permission to send or receive mail.

The node indexes and stores the contracts, then records the hosting contract's
object ID and expiry in its mailbox index. Hosting requires both:

1. The mailbox index contains the identity.
2. The node holds an unexpired hosting contract whose issuer is this node and
   whose subject is the identity.

The zero identity and the node's own identity cannot have hosted mailboxes.
The node reads the mailbox hosting contract to find the host and walks no
authority for it. A hosting contract another node issued
hosts nothing here. An indexed contract alone does not provision a mailbox.

## Expiry and deletion

Hosting contracts have no renewal operation or configurable lifetime. Expiry
stops new requests but deletes neither the index entry nor stored mail.
Deliveries and receipts then receive `route_not_found`; mail operations refuse
the owner. An admitted delivery, receipt, or wait runs to its normal end.

[`messaging.delete_mailbox`](../protocols/messaging/ops/messaging.delete_mailbox.md)
revokes tokens, withdraws local grants, unsets the alias, then removes the
mailbox index entry and owned mail together. Correspondents' copies remain.
The two signed hosting contracts remain valid until expiry;
deletion removes this node's mailbox rather than revoking those contracts.

A failure before the final write keeps the index entry for retry. If that write
fails, the entry and mail remain, but the mailbox stays unserved until a retry
removes it or a restart serves it again; tokens are already revoked. A send or
delivery admitted before withdrawal either writes before deletion or fails
with `not a messaging participant` and writes nothing.

## Authorization

The sending node asks
[`mod.messaging.send_message_action`](../protocols/messaging/types/mod.messaging.send_message_action.md)
with the sender as actor, after it checks that the sender holds the
[hosted mailbox](../protocols/messaging/types/mod.messaging.hosted_mailbox_role.md) role.
The receiving node asks
[`mod.messaging.receive_message_action`](../protocols/messaging/types/mod.messaging.receive_message_action.md)
with the recipient as actor. Both must be granted. The node defines no tenant
relationships, and no chain root answers either action: the
[external authority](../protocols/auth/README.md#external-authority) alone decides. A participant
it allows may lend the permission by contract.
With no grant, no message is sent or admitted. Permission changes apply to
subsequent checks.

A denied send returns `unknown recipient: <to>` and writes no outbox row. A
denied receive is answered `not admitted`; the sender reads
`the recipient does not take messages from you`. This answer reveals that the
answering node hosts the mailbox, but carries no reason for the denial.
An unhosted target returns `route_not_found`. [Message Delivery](message-delivery.md)
describes how those results reach the sender.

## Delegated read

`messaging.list_messages` accepts `mailbox`; `messaging.read_messages_request`
accepts `Mailbox`. An omitted value or the caller's identity selects its own
mailbox. Another identity selects a delegated read, checked in this order:

1. The caller is neither the zero identity nor this node's identity.
2. This node hosts the named mailbox.
3. [`mod.messaging.read_mailbox_action`](../protocols/messaging/types/mod.messaging.read_mailbox_action.md)
   is granted with the caller as actor and the selected `MailboxID`.

The reader authenticates as itself and needs no mailbox here. The action has
no built-in grant and no chain root answers it. The external authority grants it, to the reader or to
an identity that lends it to the reader by contract. The mailbox's own identity lends it only when the
authority allows that identity the read.
This restriction does not prevent
[`mod.shell.sudo_action`](../protocols/shell/types/mod.shell.sudo_action.md) from
allowing an identity to act as itself.

A delegated read changes no `ReadAt`, `ReceiptDueAt`, or `FetchedAt`, sends no
receipt, and follows the usual read bounds. It permits no sending, waiting, or
archiving. MCP mail tools expose no delegated read.

A denied listing is answered `not permitted`. A read learns `Mailbox` from its
input after accepting the query; denied hosting or read authority then closes
the query without an answer. Neither path reads rows on denial.

## Origin and admission

All messaging operations refuse `network` and `mcp` origins before checking the
caller or submitting an action, and answer `origin not allowed: <origin>`.
Missing required arguments and malformed argument types are answered earlier
with an `error_message` naming the argument.

Own-mailbox operations require a caller that holds the hosted mailbox role. Listing, sending, waiting, and
archiving check hosting after the origin check and again on entering the
module. `read_messages` answers `not permitted` to the zero and node identities before
reading its request;
after reading its request it checks hosting and returns
`not a messaging participant` for an unhosted own mailbox. Hosting checks
precede all mailbox reads and writes.

Creation and deletion require
[`mod.messaging.manage_mailbox_action`](../protocols/messaging/types/mod.messaging.manage_mailbox_action.md);
`messaging.mailbox` requires
[`mod.messaging.see_mailbox_action`](../protocols/messaging/types/mod.messaging.see_mailbox_action.md).
A participant holds neither.

Apphost endpoints authenticate the mailbox's token. The IPC and WebSocket
endpoints, and the HTTP endpoint for a loopback client, stamp no origin, so
participants use the mail operations there. An HTTP client at a non-loopback
address carries `network` origin, and the mail operations refuse it. MCP mail
tools call the module directly: no query origin applies, but hosting and mail
permissions still do.
An unhosted caller receives `not a messaging participant`.

The `messaging.message` and `messaging.receipt` delivery queries target mailbox
identities, not node operations. Their [admission rules](message-delivery.md#delivery)
allow links and the node's internal send path.
