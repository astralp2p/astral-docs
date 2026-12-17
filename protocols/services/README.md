# services

The `services` protocol discovers caller-specific offerings and follows changes.
Each [`services.update`](types/services.update.md) is a complete offering keyed
by [(provider identity, service name)](types/services.offering_key.md). A service
name identifies a contract, such as `player`; it need not match an operation
namespace. An offering grants no permission to invoke its operations.

| Operation | Purpose |
|-----------|---------|
| [`services.advertise`](ops/services.advertise.md) | Bind a local provider app to a fixed set of service names. |
| [`services.discover`](ops/services.discover.md) | Evaluate services for the caller and stream the visible offerings, once or with `follow`. |

```text
Provider                       Node                        Consumer
   |-- advertise ------------->|                               |
   |<-- ack -------------------|<-- discover -------------------|
   |<-- ask(caller, service) ---|                               |
   |-- answer(update) -------->|-- update, if available ------->|
   |                           |-- [incomplete], eos ---------->|
   |-- change(callers) -------->| re-evaluate for followers      |
```

Discovery defaults to hosted providers. `reach=swarm` also queries local swarm
members for the app; each member evaluates only its hosted providers. Without
service names, discovery covers every advertised service. Native
node services use the node identity as `ProviderID`. A node restart ends all
bindings and streams; providers and consumers reopen them.

## Protocol rules

* Advertising requires the caller's app identity and
  [`mod.services.advertise_service_action`](types/mod.services.advertise_service_action.md)
  for each name. The node's user and every holder of the
  [hosted identity](../apphost/types/mod.apphost.hosted_identity_role.md) role pass it, so an
  app this node hosts holds it from its
  [`apphost.register`](../apphost/ops/apphost.register.md) on.
  The node identity and queries arriving over a link are rejected. See
  [Session Identity](../../topics/session-identity.md).
* An [answer](types/services.answer.md) echoes the ask's `RequestID`.
  `Update.Name` must equal the asked `Service`; a mismatch fails the binding
  and removes its shown offerings.
* `Available: false` is a provider's answer. Discovery asks no action of the caller: what
  the caller holds filters the offerings and never refuses the request. An offering reaches the
  caller when its provider is open and the caller is a swarm caller, or when the caller holds
  [`mod.services.discover_service_action`](types/mod.services.discover_service_action.md)
  for the service on the provider's node. A provider is open unless it
  advertised `open: false` or its node's
  [private list](types/mod.services.private_list.md) covers it. See
  [Visibility](ops/services.discover.md#visibility).
* [`services.not_granted`](types/services.not_granted.md) opens a stream that
  names services when the caller lacks the discovery action for some of them. A follow
  applies later contracts, withdrawals and membership changes, and sends a
  new list when one alters it. See
  [Authority changes](ops/services.discover.md#authority-changes).
* [`services.incomplete`](types/services.incomplete.md) precedes `eos` when
  initial work remains unresolved or fails. It does not invalidate received
  offerings. A close before `eos` is discovery failure.

The [Services topic](../../topics/services.md) provides examples and the
[consumer outcome table](../../topics/services.md#reading-the-outcome).

## Types

* [`services.update`](types/services.update.md) – one complete offering
* [`services.tagged_update`](types/services.tagged_update.md) – an offering with its provider's visibility, from a swarm member
* [`services.not_granted`](types/services.not_granted.md) – requested services the caller does not hold the discovery action for
* [`services.offering_key`](types/services.offering_key.md) – provider identity and service name
* [`services.operations_list`](types/services.operations_list.md) – operations an offering exposes
* [`services.ask`](types/services.ask.md) – node to provider: evaluate one service for one caller
* [`services.answer`](types/services.answer.md) – provider to node: the evaluated offering
* [`services.change`](types/services.change.md) – provider to node: some callers' offerings may have changed
* [`services.incomplete`](types/services.incomplete.md) – the initial attempt did not complete
* [`services.removed`](types/services.removed.md) – shown offerings that left the caller's view, with the cause
* [`mod.services.advertise_service_action`](types/mod.services.advertise_service_action.md) – advertise one service; a derived action
* [`mod.services.discover_service_action`](types/mod.services.discover_service_action.md) – discover one service on one node; a grantable action
* [`mod.services.discovery_scope`](types/mod.services.discovery_scope.md) – the services and nodes a discovery clause allows
* [`mod.services.discovery_rule`](types/mod.services.discovery_rule.md) – one rule of a discovery scope
* [`mod.services.private_list`](types/mod.services.private_list.md) – the node's providers made private by the user
* [`mod.services.private_entry`](types/mod.services.private_entry.md) – one entry of the private list
