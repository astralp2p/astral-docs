# App Routing

* An [`App`](../core-definitions/app.md) is reached the way a [`Node`](../core-definitions/node.md)
  is: by addressing a [`Query`](../core-definitions/query.md) to its
  [`Identity`](../core-definitions/identity.md). An `App` holds no
  [`Link`](../core-definitions/link.md) of its own, so a `Query` addressed to it travels over the
  `Links` its host `Node` holds and the `Node` relays it the last hop.
* A caller names the target `App` and nothing else. It does not name the `Node` hosting the target,
  learns no `Node` from the exchange, and arranges no route: resolving the target to a host is the
  calling `Node`'s work, and it is done from state the `Node` already holds.
* Within a [`Swarm`](../core-definitions/swarm.md) whose members hold each other's `App`
  [`Contracts`](../core-definitions/contract.md), an `App` on one `Node` is therefore directly
  addressable from an `App` on another, and neither `App` arranges the route.

## The contract an app signs

* An `App` signs a `Contract` with its host `Node` carrying a
  [`Permit`](../core-definitions/permit.md) for
  [`mod.nodes.relay_for_action`](../protocols/nodes/types/mod.nodes.relay_for_action.md). The `App`
  is the `Issuer` and the `Node` is the `Subject`: the `App` permits that `Node` to relay on its
  behalf.
* The `Contract` is signed when the `App` registers. `apphost.register` files a registration
  request in [SwarmState](user-and-swarm.md#what-a-swarm-is) for the host. Once an approver that
  auth allows approves it ([Node Policies, Answering requests](node-policies.md#answering-requests)),
  the host mints an `Identity` and signs the `Contract` in one step. The `Contract` is the result of
  the request. On a `Node` no [`User`](../core-definitions/user.md) has claimed, SwarmState holds no request: the host mints the
  `Identity` and signs the `Contract` at once when `register_self_approve` is on, and declines the
  registration otherwise. There is no second path — an `App` does not bring an `Identity` of its own
  to a `Node`.
* The `Contract` is what makes an `App` addressable. An `Identity` no `Contract` names is an
  `Identity` no `Node` relays for, and a `Query` addressed to it resolves to no host.
* The `Contract` carries the relay `Permit` and routes nothing else. An `App` that needs another
  `Permit` asks the swarm for it with
  [`apphost.request_contract`](../protocols/apphost/ops/apphost.request_contract.md).
* An `App` hosted on several `Nodes` signs a `Contract` with each. The `Identities` are distinct —
  a `Node` assigns its own — so an `App` on two `Nodes` is two `Identities`, never one reachable at
  two places.

## Resolving the host

* A `Node` routing a `Query` whose `Target` is an `App` searches the `Contracts` it holds for those
  the `Target` issued carrying a `mod.nodes.relay_for_action` `Permit`, and takes each `Subject` as
  a `Node` hosting the `Target`. Those `Nodes` are the relay candidates.
* A `claimed` `Node` ([User and Swarm](user-and-swarm.md)) keeps as candidates only the
  `Subjects` that are current members of its
  [`Local Swarm`](../core-definitions/local-swarm.md). A `Subject` the `User` expelled, or whose
  membership `Contract` expired, is no candidate, so the `Node` does not link to it for this
  `Query`. A `Node` that is not `claimed` keeps every `Subject`. A `Node` is never its own
  candidate.
* The `Node` links to a candidate and sends the `Query` as a relay frame naming the original
  `Caller` and the `Target`, rather than as a `Query` of its own. The framing is in
  [`Link Multiplexer`](link-mux.md). The receiving `Node` authorizes the relay from the `Contracts`
  it holds ([Authorizing the relay](#authorizing-the-relay)).
* The `Node` tries the candidates one at a time, in the order it found them. The first candidate
  that accepts the `Query` ends the routing. A candidate that does not accept does not end it, and
  the next candidate is tried.
* A `Node` that holds candidates tries them before it links to the `Target`. A `Link` the `Node`
  already holds to the `Target` takes the `Query` ahead of every candidate. When no candidate
  accepts, the `Node` does not link to the `Target` afterwards. Linking to the candidates shares one
  budget of 120 s, which the caller's deadline ends earlier.
* Each candidate that does not accept leaves one of three answers: a refusal (any `Reject Code`
  other than `7`, the generic `1` included), unavailable (`Reject Code` `7`, or a candidate the
  `Node` could not reach), or no route (the candidate answered
  [no route here](link-mux.md#response-semantics)).
* When no candidate accepts, the `Query` fails with the first refusal; with no refusal, it fails as
  unavailable (`7`) when any candidate was unavailable; otherwise it fails as route not found.
* Resolution consults the `Contracts` the `Node` holds, and no other source: a `Node` asks no member
  for a `Contract` it lacks, and sends no `Contract` of the calling `App` along with the `Query`.
  SwarmState delivers the relay `Contracts` of the `Apps` every member hosts ([Reach](#reach)). A
  `Query` routed before SwarmState delivered a `Contract` finds no candidate and fails as route not
  found, and a relay that still lacks the calling `App`'s `Contract` after a wait of up to 5 s
  refuses the `Query` ([Authorizing the relay](#authorizing-the-relay)). The next `Query` finds the
  `Contract` once the synchronisation has delivered it.
* A `Node` that holds no candidate tries to link to the `Target` itself, for up to 120 s. When it
  cannot, the `Query` fails as unavailable (`7`) if the `Node` holds an endpoint of the `Target`,
  since a later attempt may link to it, and as route not found otherwise.

## Authorizing the relay

* A `Node` receiving a relayed `Query` whose `Caller` is not the `Node` on the other end of the
  `Link` authorizes the relay before routing it: the relaying `Node` must be permitted to relay for
  that `Caller`.
* A `claimed` `Node` first requires the relaying `Node` to be a current member of its
  `Local Swarm`. It refuses a relaying `Node` that is not one, an expelled or lapsed former member
  included, whatever `Contracts` it holds, with the refused code (`1`), and it refuses as well when
  it cannot read its `Local Swarm`. A `Node` that is not `claimed` skips this check. A relayed
  `Query` whose `Caller` is the relaying `Node` itself is not a relay and is not checked.
* The permission resolves through the `Contract` the `Caller` issued. The relaying `Node` is its
  `Subject`, and re-evaluating as the `Issuer` reaches an `Identity` relaying for itself, which is
  permitted. Authority therefore flows from the `App` that granted it and from nowhere else.
* A `Node` that holds no `Contract` for the `Caller` refuses the relay, after the wait below where
  the wait applies. Holding one is what distinguishes a `Caller` a `Node` will carry from one it
  will not.
* A `claimed` `Node` that holds no such `Contract` when a member's relay arrives waits up to 5 s for
  one. SwarmState can deliver it after the relayed `Query`: an `App` that registers on a member and
  at once calls an `App` on another member reaches that member before its relay `Contract` does. The
  `Node` re-evaluates the relay after each `Contract` it indexes during the wait, and routes the
  `Query` as soon as one permits it. When the wait ends, it refuses the relay with the refused code
  (`1`).
* The membership check refuses a relaying `Node` before any `Contract` is read, and that refusal
  never waits.
* A `Node` that holds no such `Contract` when the relay arrives refuses it at once, with no wait,
  when the `Node` is not `claimed` or the `Caller` is the `User`, the `Node` itself or a member of its
  `Local Swarm`. A `Node` that is not `claimed` follows no SwarmState, so no relay `Contract` whose
  `Subject` is the relaying `Node` reaches it during a wait. A `Node` never indexes a relay
  `Contract` that its `User`, the `Node` itself or a member issued, so no such `Contract` can
  arrive.
* A `Node` that already holds a relay `Contract` the `Caller` issued to the relaying `Node` refuses
  at once, with no wait, a relay that no `Contract` it holds permits. The held `Contract` counts
  whether it is active, withdrawn
  ([`apphost.withdraw_relay`](../protocols/apphost/ops/apphost.withdraw_relay.md)) or expired.
  That `Contract` already arrived, so SwarmState has nothing left to deliver and a wait would end
  in the same refusal. A relay `Contract` the `Caller` issued to another `Node` does not end the
  wait: an `App` that moved to a new host still waits for its `Contract` to the new relaying
  `Node`.
* The `Caller`'s deadline still applies during the wait. When it ends, the relaying `Node` ends the
  `Query` as a timeout for the `Caller` and sends a `reset` for its session
  ([Sessions](link-mux.md#sessions)). The waiting `Node` ends the wait at that `reset`, routes
  nothing, and answers the refused code (`1`). The relaying `Node` drops that answer, since it holds
  no session for the `Query` any more.
* When the `Link` that carried the relayed `Query` closes during the wait, the wait ends at once.
  The `Node` routes nothing and answers nothing.

## Failures

* A `Query` to an `App` ends in one of the
  [Routing outcomes](../core-definitions/query.md#routing-outcomes), and the `Caller` acts on it:

| Outcome | Typical cause | `Caller` action |
|---------|---------------|-----------------|
| unavailable (`7`) | host unreachable, host's `Link` closed while routing, host starting | retry with backoff, 1 s doubling to 30 s, bounded |
| timeout | host behind a dead `Link` | retry with backoff, bounded |
| route not found | `App` not registered on its host, removed, unknown, its relay `Contract` not held by the `Node` yet, or every host a former member | discover again, or stop |
| rejected `1` or another code | host refused the relay, for example because it holds no `Contract` of the calling `App` or the relayer was expelled from the `Swarm`, or the `App` refused the `Query` | stop |
| target not allowed | the `Caller`'s `Node` policy excludes the `Target` | stop |

* An `App` that is removed from its host and an `App` that is not registered on it yet both answer
  route not found: a host answers [no route here](link-mux.md#response-semantics) for either.

## Answering

* A `Node` routes a `Query` reaching it to the `App` whose `Identity` the `Target` names, over the
  handler that `App` registered.
* Registering the handler is local-only: `apphost.register_handler` refuses a `Query` arriving over
  the network, so an `App` registers with the `Node` hosting it and never across a `Link`.
* Answering is not. A handler serves whatever its `Node` routes to it, and a relayed `Query` is
  served exactly as a local one is. An `App` that must distinguish the two reads the `Query`'s
  origin and decides for itself; the `Node` draws no such line on its behalf.

## Reach

* A `Node` holds an `App`'s `Contract` only if SwarmState delivered it or the `Node` signed it as the
  host. A host adds the relay `Contract` of each `App` it hosts to its own SwarmState when it
  indexes it, at registration. Every member pulls what it lacks from the peers it is linked to, so a
  `Contract` reaches the whole `Swarm` without the `Node` linking to the host. A new member learns
  the `Apps` of the whole `Swarm` from the first peer it follows, before it links to their hosts.
* A relay `Contract` is one that carries a `Permit` for `mod.nodes.relay_for_action`, alone or
  beside other `Permits`. Routing finds an `App`'s hosts by that `Permit`, so every relay
  `Contract` routes.
* SwarmState admits a relay `Contract` only when both signatures verify and its `Subject` is a
  member of the `Swarm`. Admission reads no clock and no expulsion, so every `Node` keeps the same
  set.
* A `Node` indexes a relay `Contract` for routing only when it passes one admission rule:
  * its `Subject` is the `Node` itself or a member of the `Node`'s
    [`Local Swarm`](../core-definitions/local-swarm.md), and an expelled `Node` is not a member;
  * the `Issuer` signature and the `Subject` signature verify;
  * it has not expired.
* The rule holds on every path into the index: a `Contract` SwarmState delivers, a `Contract` the
  `Node` signs for an `App` it hosts, and a `Contract` the `Node` reads again from its own storage
  when it rebuilds its index. A rebuilt index therefore holds no `Contract` whose `Subject` has been
  expelled.
* An unrelated `App` acquires no route by itself: the `Subject` of a relay `Contract` is a member
  that signed it, so only a host in the `Swarm` makes an `App` reachable.
* The reach of an `App` `Identity` is therefore the `Swarm` its host belongs to. In a
  [`Local Swarm`](../core-definitions/local-swarm.md) that `Swarm` is one `User`'s own `Nodes`: an
  `App` addresses its counterpart on any of them, and an `App` outside the `Swarm` addresses none.
