# Services

The [`services`](../protocols/services/README.md) protocol discovers what providers
offer a caller. A provider is an [App](../core-definitions/app.md), or a
[Node](../core-definitions/node.md) offering a native service such as `nat`,
`gateway` or [`sys`](../protocols/sys/README.md#device). A service name identifies
a contract, such as `player`; it need not match an operation namespace.

An [offering](../protocols/services/types/services.update.md) is a complete,
caller-specific answer keyed by `(ProviderID, Name)`. Its `Info` bundle carries
service-defined terms, typically an
[operations list](../protocols/services/types/services.operations_list.md).
Different callers can receive different offerings. Discovery evaluates providers
afresh; an offering grants no permission to run its operations.

```text
Provider app                  Node                         Consumer app
     |-- advertise player ---->|                                |
     |<-- ack -----------------|<-- discover player ------------|
     |<-- ask(caller, player) --|                                |
     |-- answer(update) ------>|-- update, if available -------->|
     |                         |-- eos ------------------------>|
     |                         |                initial attempt ends
     |-- change(callers) ----->|                with follow:
     |<-- ask(caller, player) --|                                |
     |-- answer(update) ------>|-- update --------------------->|
```

## Advertising a service

[`services.advertise`](../protocols/services/ops/services.advertise.md) binds the
calling app to a fixed set of names on its hosting node. Admission claims every
`(provider, name)` pair or none; an existing binding for any pair refuses the
whole set. The initial [`ack`](../primitive-types/ack.md) confirms readiness.

### Provider rules

* **Identity and permission:** the caller must be an app identity holding
  [`mod.services.advertise_service_action`](../protocols/services/types/mod.services.advertise_service_action.md)
  for each name. The [hosted identity](../protocols/apphost/types/mod.apphost.hosted_identity_role.md)
  role passes it. The host issues the app its hosting contract with that role when
  [`apphost.register`](../protocols/apphost/ops/apphost.register.md) mints the app, and no
  contract can carry the action. A query over a link is
  answered `origin not allowed: network`; the node identity, or a caller that
  does not hold the action, is answered `not permitted`. With default apphost settings, a token-less session is denied
  before routing. See [Session Identity](session-identity.md).
* **Answer correlation:** each [`services.ask`](../protocols/services/types/services.ask.md)
  names one caller and service. The provider's
  [`services.answer`](../protocols/services/types/services.answer.md) echoes
  `RequestID`; `Update.Name` must equal the asked `Service`. A mismatched name
  fails the binding, removes its shown offerings, and marks its unresolved
  initial evaluations incomplete. The node supplies `ProviderID`.
* **Unavailable is an answer:** `Available: false` means nothing is offered to
  this caller. The binding stays open.
* **Changes trigger evaluation:** [`services.change`](../protocols/services/types/services.change.md)
  selects callers whose followed services need re-evaluation. The node sends
  new asks; providers do not push unsolicited offerings.
* **Visibility:** `open` (default true) lets every swarm caller find the
  binding with no grant. A provider whose existence is sensitive, such as a
  wallet, advertises with `open: false`; only callers holding the discovery
  action then find it. See [Who sees an offering](#who-sees-an-offering).

Closing the binding releases its names and removes its shown offerings.
Re-advertising starts fresh. The
[operation reference](../protocols/services/ops/services.advertise.md#the-binding)
defines malformed-message and timeout handling. Native node services use an
internal evaluator; they do not call `services.advertise` as the node identity.

A Go provider uses its app registration; the SDK constructs the answer envelope:

```go
p := servicescli.NewProvider(map[string]servicescli.OfferingFunc{
	"player": func(ctx *astral.Context, caller *astral.Identity) (*services.Update, error) {
		info := astral.NewBundle()
		info.Append(&services.OperationsList{Operations: []astral.String8{"player.play", "player.pause"}})
		return &services.Update{Available: true, Info: info}, nil
	},
})
apps.Serve(ctx, router, apps.WithServices(p)) // advertises on every (re)registration

p.Change(caller) // this caller's offering may have changed
p.ChangeAll()    // every following caller's
```

An astral-js provider evaluates callers on a connected host:

```ts
const binding = await advertise(host, {
  'chat-room': (caller) => (members.has(caller) ? { info: [] } : null), // null: unavailable
});
binding.change(bob);
```

## Discovering services

[`services.discover`](../protocols/services/ops/services.discover.md) requests
services from the app's node. With `services` it discovers the named services;
without it, every advertised service. Admission fixes the initial contributions:
local providers for the discovered services, plus swarm members when
`reach=swarm`. The node evaluates them for the caller and streams the visible
available offerings as they arrive. A `follow` requires `services`.

An [`eos`](../primitive-types/eos.md) ends the initial attempt. Without `follow`, the channel then closes.
With `follow`, it stays open for updated offerings, withdrawals, new providers,
and provider removals. Updates replace the complete offering for a key; slow
readers receive the latest value, not every intermediate value. A write timeout
disconnects the consumer.

```go
w, _ := servicescli.Watch(ctx, []string{"player"}) // follow, keeping the current set
<-w.Initial()
for range w.Changed() {
	render(w.Offerings())
}
```

### Reading the outcome

| Signal | Meaning and consumer action |
|--------|-----------------------------|
| [`services.not_granted`](../protocols/services/types/services.not_granted.md) | The caller holds no discovery clause for the listed services on some contributing node; private offerings there are filtered, and open ones still arrive only to a [swarm caller](#who-sees-an-offering). No app can obtain the clause, so an app is always listed. On a follow, a later one replaces the list after an authority change; an empty list means every requested service is granted. |
| `services.update`, `Available: true` | Add or replace the offering for `(ProviderID, Name)`. |
| `services.update`, `Available: false` | The provider withdraws a previously shown offering; remove that key. An initially unavailable offering is not sent. |
| [`services.removed`](../protocols/services/types/services.removed.md) | The listed keys left the caller's view; remove them. `Cause` says why: `member_lost` (on a follow the node retries the swarm member, and the offerings may return as updates), `member_left`, `member_removed`, `binding_closed`, or `hidden`. |
| `eos` without `services.incomplete` | Initial evaluation completed, including unavailable and filtered answers. No offerings can mean no providers, no available answers, or no visible ones. |
| [`services.incomplete`](../protocols/services/types/services.incomplete.md), then `eos` | Some initial work timed out, lost its provider, or failed at a swarm member. Keep current offerings; the named services may lack results. |
| [`error_message`](../primitive-types/error_message.md), then close before any update | Invalid arguments, or `follow` without `services`; no provider was evaluated. |
| apphost `error_msg{denied}` | Session admission failed; a token-less session cannot discover under the default gate. |
| Close before `eos` | Discovery failed; this is not a successful empty result. |

`Available: false` is a provider's answer. A filtered offering is never sent,
so it reads as an absent provider. `services.incomplete` is partial completion,
not discovery failure; it names services, never providers or nodes. A follow can receive later updates
after an incomplete initial attempt.

### Who sees an offering

Every caller may discover; the requesting node filters what reaches it. An
offering of provider `P` for service `S` on node `N` reaches the caller when
`P` is open on `N` and the caller is a swarm caller, or when the caller holds
[`mod.services.discover_service_action`](../protocols/services/types/mod.services.discover_service_action.md)
for `S` on `N`.

* **Swarm caller:** the user, or an app hosted on this node or on a
  node of the user's swarm that holds the
  [swarm manager](../protocols/user/types/mod.user.swarm_manager_role.md) role. A node is never a swarm
  caller, and neither is a friend's app.
* **Open:** the binding advertised `open: true`, the default, and no entry of
  `N`'s private list covers it.

| Caller | Open `player` | Private `bitcoin-wallet` |
|--------|---------------|--------------------------|
| [Swarm](../core-definitions/swarm.md) app | shown | hidden |
| A swarm manager | shown | shown |
| Friend's app | hidden | hidden |
| The user | shown | shown |

Every provider of a discovered service is asked, so a private provider learns
who asked even when the answer is filtered. Asks always carry the caller
identity. A consumer that must reach one specific provider pins its
`ProviderID`.

The user and every node of the swarm that holds the
[swarm manager](../protocols/user/types/mod.user.swarm_manager_role.md) role hold the
action for every service. No other node holds it by default, and a node never holds it
for itself.

The user can hide a provider without changing the app: an entry of the node's
[`mod.services.private_list`](../protocols/services/types/mod.services.private_list.md)
at `/mod/services/private` makes the providers it covers private. An entry
never makes a private provider open; only the user and a swarm manager see a private
provider.

```shellsession
$ echo '{"Type":"mod.services.private_list","Object":{"Entries":[{"Service":"player","ProviderID":null}]}}' \
    | astral-query tree.set -path /mod/services/private -in json
```

Only the user and a swarm manager hold
[`mod.services.discover_service_action`](../protocols/services/types/mod.services.discover_service_action.md),
each for itself as the direct caller. No
[chain root](../protocols/auth/README.md#chain-roots) answers it, so a clause for it grants only what the
[external authority](../protocols/auth/README.md#external-authority) allows its issuer,
and the user and a swarm manager approve no request for it. An app sees an offering that is open
when it is a swarm caller, and no private provider otherwise. A
[`mod.services.discovery_scope`](../protocols/services/types/mod.services.discovery_scope.md)
pairs services with allowed nodes; an unconstrained clause allows nothing, and
[`apphost.request_contract`](../protocols/apphost/ops/apphost.request_contract.md) still refuses a
discovery clause whose scope names no service.

## Discovering across the swarm

`reach=local` uses hosted providers. `reach=swarm` also queries every other
[Local Swarm](../core-definitions/local-swarm.md) member and merges the results:

```text
App -- discover(reach=swarm) --> Hosting node
                                  |-- evaluate local providers for App
                                  +-- discover(for=App, reach=local) --> Member
                                                                         |
                                             evaluate member's providers for App
```

The hosting node queries a member as itself with `for=App`. The member already
holds the app's
[hosting](../protocols/apphost/types/mod.apphost.hosted_identity_role.md)
contract, which reaches every member through the SwarmState sync. The member
checks that the sending node issued that contract, evaluates all its providers
for the app and tags each offering with the provider's visibility on the member.
A hosting node that holds the
[`discover_service_action`](../protocols/services/types/mod.services.discover_service_action.md)
for every named service receives every offering. Any other member node receives
the open ones alone, so an app on a node without a power still finds the open
services of the whole swarm. The hosting node filters
the tagged offerings by the visibility the member tagged. Forwarding stops there. The
[discovery reference](../protocols/services/ops/services.discover.md) defines member failure, incomplete results, and follow retries.

## Using an offering

The consumer addresses an offered operation to `ProviderID`, for example
`<ProviderID>:player.play`. Local providers are reached directly; remote apps
are reached through their hosting node under its hosting contract. Native node
services are addressed to the node identity. [App Routing](app-routing.md)
defines these routes. Each operation checks permission when invoked.

A query to a listed provider can still fail. The consumer acts on its
[routing outcome](../core-definitions/query.md#routing-outcomes):

| Outcome | Consumer action |
|---------|-----------------|
| unavailable (`query_rejected_msg{Code: 7}`) | Retry with backoff, 1 s doubling to 30 s, bounded. |
| `timeout` | Retry with backoff, bounded. The provider's path may be dead while it is still listed. |
| `route_not_found` | The provider is restarting or removed. Wait for the next discovery update, or discover again. |
| `query_rejected_msg` with another code | The provider or its host refused. Stop. |
| `target_not_allowed` | The consumer's node policy excludes the provider. Stop. |

Discovery does not observe failed queries: a provider behind a dead link stays
listed until the link closes, and a provider whose handler is gone stays listed
until its binding ends.

## Lifetimes and limits

The [advertise reference](../protocols/services/ops/services.advertise.md) limits
one binding to 1–64 distinct names: each name is non-empty, contains no comma
or surrounding whitespace, and fits [`string8`](../primitive-types/string8.md). Only one live binding owns each
`(provider, name)` pair; a reconnect can conflict until the old binding closes.

A node restart ends all bindings and discovery streams. Providers advertise
again; consumers discover again. astrald's initial budget is 5 s, request timeout
10 s, and consumer write timeout 10 s. These values are implementation settings,
not protocol constants.
