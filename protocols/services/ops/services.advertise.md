# services.advertise

The operation binds the calling provider app to a fixed set of service names
on its hosting node. The channel remains open for the binding's lifetime;
closing it releases all names. Advertising registers no operation and offers
nothing until a provider answers an evaluation request.

## Admission

The caller is the provider.

The node asks [`mod.services.advertise_service_action`](../types/mod.services.advertise_service_action.md) again after each contract indexed whose issuer or
subject is the provider, and after each [`mod.user.swarm_member_joined`](../../user/types/mod.user.swarm_member_joined.md)
or [`mod.user.swarm_member_left`](../../user/types/mod.user.swarm_member_left.md)
event. A provider that no
longer holds it loses every binding: the node closes each advertise channel
without an error object, and streams that showed its offerings receive
[`services.removed`](../types/services.removed.md) with cause `binding_closed`.

An app this node hosts holds the action as itself from its registration on:
the hosting contract every
[`apphost.register`](../../apphost/ops/apphost.register.md) signs gives it the hosted identity
role, and the role backs the action. The node's token authenticates as the rejected node
identity. Under default apphost
settings, a token-less session receives `error_msg{denied}` before routing.
See [Session Identity](../../../topics/session-identity.md).

`services` contains 1–64 distinct, comma-separated names. Each name is non-empty,
contains no comma or surrounding whitespace, and fits `string8`. The set remains
fixed until the binding closes.

Admission claims every `(provider, name)` pair or none. A pair held by another
live binding refuses the entire set and leaves the existing binding untouched.

## Visibility

`open` declares who may find the binding's offerings. An open binding is
visible to every swarm caller. A private binding (`open: false`) is visible
only to a caller holding
[`mod.services.discover_service_action`](../types/mod.services.discover_service_action.md)
for the service on this node. A swarm caller is the user, or an app hosted on
this node or on a node of the user's
[Local Swarm](../../../core-definitions/local-swarm.md) that holds the
[swarm manager](../../user/types/mod.user.swarm_manager_role.md) role; a node never is (see
[Visibility](services.discover.md#visibility)). The discovery action makes a binding visible to its holder whether the
binding is open or private.

The flag covers every name of the binding and stays fixed until the binding
closes. A provider offering open and private services advertises twice. The
flag never affects another provider of the same name.

The node's [private list](../types/mod.services.private_list.md) can make an
open binding private. Nothing makes a private binding open. The effective
visibility is private when an entry of the list covers the binding, and the
binding's `open` otherwise.
[`services.discover`](services.discover.md#visibility) applies it.

## Authorization

Asks [`mod.services.advertise_service_action`](../types/mod.services.advertise_service_action.md)`{Service}` once for each name of `services`, before it binds. One refused name refuses the whole set. If no row passes, it returns `error_message` `not permitted`. A query over a [Link](../../../core-definitions/link.md) is answered `origin not allowed: network`. The zero identity and the node identity, which the router runs a local query that carries no identity as, are answered `not permitted` without asking.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| services | `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |

## Arguments

* services (string8, required) – The service names of the binding, comma-separated.
* open (bool) – If true, swarm callers find the binding without the discovery action. Defaults to true.
* in (string8) – Input format.
* out (string8) – Output format.

## The binding

The initial `ack` confirms readiness. The open channel then carries:

| Direction | Object | Rule |
|-----------|--------|------|
| node → provider | [`services.ask`](../types/services.ask.md) | One service and caller; at most one outstanding ask per binding and caller. |
| provider → node | [`services.answer`](../types/services.answer.md) | Echo `RequestID`; `Update.Name` must equal the asked `Service`. |
| provider → node | [`services.change`](../types/services.change.md) | Select callers for re-evaluation of followed services. |

Every ask requires an answer. `Available: false` means nothing is offered to
that caller and keeps the binding open. The node supplies `Update.ProviderID`.

For an outstanding ask, a missing `Update`, mismatched `Update.Name`, or a
non-empty `ProviderID` different from the binding's provider fails the binding.
An undecodable frame, unexpected object, or change with `All: false` and no
callers also fails it. Closure removes shown offerings through
[`services.removed`](../types/services.removed.md) with cause `binding_closed`
and marks unresolved initial
evaluations in [`services.incomplete`](../types/services.incomplete.md).

The node retires unanswered asks at its request timeout. An answer with no
matching outstanding `RequestID`, including a late answer, is ignored.

## Liveness

The node may send `services.ask` at any time, including a repeated ask for a
caller and service the provider already answered. The provider answers a
repeated ask like any other ask.

While a follow stream of a caller requests a service of the binding, the node
probes the binding: once per probe interval (60 s by default) it re-asks the
provider for that caller and service. A probe is an ordinary `services.ask`.
A probe's answer equal to the caller's current view sends nothing to the
caller. The next probe asks again for a re-evaluation whose ask was retired;
the late answer is ignored.

The node may end a binding whose asks go unanswered. By default the node ends
the binding at 2 consecutive retired asks; a valid answer resets the count.
With the default request timeout of 10 s, a provider that stops answering is
ended within about 140 s of its last answer. A native registration is never
probed or ended for unanswered asks.

Whenever the node ends a binding, it closes the advertise channel. Closure
releases every name of the binding, so the provider may advertise them again
at once. A provider whose channel closes while it still runs advertises again
to stay discoverable.

## Returned objects

* `error_message`, then close: invalid names or an already-bound pair.
* `ack`, then the binding exchange: successful admission. This is a
  [readiness ack](../../../topics/op-modes.md#control-signals).

## Examples

```shellsession
$ astral-query services.advertise -services player -out text
#[ack]
```

A provider visible only to callers that hold the discovery action:

```shellsession
$ astral-query services.advertise -services bitcoin-wallet -open false -out text
#[ack]
```
