# Mailbox Hosting

A node hosts a [`messaging`](../protocols/messaging/README.md) mailbox under a
contract it issues to the mailbox identity. Hosting, relaying, sending,
receiving, and reading another mailbox are separate permissions.

## Hosting

[`messaging.create_mailbox`](../protocols/messaging/ops/messaging.create_mailbox.md)
mints an identity, an optional alias, an apphost access token, and two signed
contracts. Both contracts have this node as issuer and the mailbox identity as
subject. Each lasts ten 365-day years and has one unconstrained permit with
`Delegation` 0:

* [`mod.apphost.hosted_app_action`](../protocols/apphost/types/mod.apphost.hosted_app_action.md),
  the hosted_app contract, attests that this node hosts the identity, so the
  swarm finds its host and relays queries for it
  ([App Routing](app-routing.md#the-contract-a-host-issues)).
* [`mod.messaging.host_mailbox_action`](../protocols/messaging/types/mod.messaging.host_mailbox_action.md),
  the hosting contract, attests that this node hosts its mailbox.

The node holds the new identity's key and signs for both parties: as issuer
with its own key, and as subject with the identity's key. The identity
is a mailbox participant, not a node user; creating the mailbox signs it no
claim contract. Neither contract grants permission to send or receive mail.

The node indexes and stores the contracts, then records the hosting contract's
object ID and expiry in its mailbox index. Hosting requires all three:

1. The mailbox index contains the identity.
2. The indexed hosting contract has not expired.
3. `host_mailbox_action` with the mailbox identity as actor and this node as
   `Host` is authorized.

The zero identity and the node's own identity cannot have hosted mailboxes.
The walk starts at the mailbox identity, takes the hosting contract whose
subject it is, and continues at its issuer; the action's root rule allows when
that issuer is `Host`. The rule never answers for the mailbox itself, so the
contract never lets the mailbox act as the node. A hosting contract another
node issued to the mailbox does not make this node its host. Constrained
hosting permits are refused. An indexed contract alone does not provision a
mailbox.

The guards of the hosted_app contract apply to the hosting contract too. A
node indexes no hosting contract whose subject is this node, the user or a
member of its Local Swarm, or whose issuer the user expelled, and SwarmState
admits one only when its issuer is a member
([App Routing, Reach](app-routing.md#reach)).

## Expiry and deletion

Hosting contracts have no renewal operation or configurable lifetime. Expiry
stops new requests but deletes neither the index entry nor stored mail.
Deliveries and receipts then receive `route_not_found`; mail operations refuse
the owner. An admitted delivery, receipt, or wait runs to its normal end.

[`messaging.delete_mailbox`](../protocols/messaging/ops/messaging.delete_mailbox.md)
revokes tokens, withdraws local grants, unsets the alias, then removes the
mailbox index entry and owned mail together. Correspondents' copies remain.
Signed hosted_app and hosting contracts remain valid until expiry; deletion
withdraws this node's indexed mailbox rather than revoking those contracts.

A failure before the final write keeps the index entry for retry. If that write
fails, the entry and mail remain, but the mailbox stays unserved until a retry
removes it or a restart serves it again; tokens are already revoked. A send or
delivery admitted before withdrawal either writes before deletion or fails
with `not a messaging participant` and writes nothing.

## Authorization

The sending node asks
[`mod.messaging.send_action`](../protocols/messaging/types/mod.messaging.send_action.md)
with the sender as actor. The receiving node asks
[`mod.messaging.receive_action`](../protocols/messaging/types/mod.messaging.receive_action.md)
with the recipient as actor. Both must be granted. The node defines no tenant
relationships; `auth` handlers, contracts, or an external authority decide.
With no grant, no message is sent or admitted. Nonempty permit constraints are
refused for both actions. Permission changes apply to subsequent checks.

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
no built-in grant and refuses every permit, including unconstrained permits.
Only an `auth` handler or external authority grants it directly to the reader.
This restriction does not prevent `sudo_action` from allowing an identity to
act as another identity.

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

Own-mailbox operations require a hosted caller. Listing, sending, waiting, and
archiving check hosting after the origin check and again on entering the
module. `read_messages` answers `not permitted` to the zero and node identities before
reading its request;
after reading its request it checks hosting and returns
`not a messaging participant` for an unhosted own mailbox. Hosting checks
precede all mailbox reads and writes.

Creation and deletion require `admin_manage_apps_action`; `messaging.mailbox`
requires `see_node_state_action`. A participant holds neither by default.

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
