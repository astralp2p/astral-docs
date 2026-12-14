# App Routing

* An [`App`](../core-definitions/app.md) is reached the way a [`Node`](../core-definitions/node.md)
  is: by addressing a [`Query`](../core-definitions/query.md) to its
  [`Identity`](../core-definitions/identity.md). An `App` holds no
  [`Link`](../core-definitions/link.md) of its own, so a `Query` addressed to it travels over the
  `Links` its host `Node` holds and the `Node` relays it the last hop.
* A caller names the target `App` and nothing else. It does not name the `Node` hosting the target,
  learns no `Node` from the exchange, and arranges no route: resolving the target to a host is the
  calling `Node`'s work, and it is done from state the `Node` already holds.
* Within a [`Swarm`](../core-definitions/swarm.md) whose members hold the `hosted_app`
  [`Contracts`](../core-definitions/contract.md) of each other's `Apps`, an `App` on one `Node` is
  therefore directly addressable from an `App` on another, and neither `App` arranges the route.

## The contract a host issues

* A host `Node` issues each `App` it hosts one `Contract`: the `Node` is the `Issuer`, the `App`
  is the `Subject`, and the `Contract` carries one [`Permit`](../core-definitions/permit.md) for
  [`mod.apphost.hosted_app_action`](../protocols/apphost/types/mod.apphost.hosted_app_action.md),
  with `Delegation` 0 and no constraints. It is the `App`'s `hosted_app` `Contract`, and it reads
  `<node> grants <app> hosted_app depth 0 until <time>`.
* Both parties sign it. The host signs as `Issuer` with its own key, and as `Subject` with the
  key of the `App`, which the host minted and holds. The host stores the `App`'s key before it
  indexes the `Contract`. The `App`'s signature is its consent to be hosted, and the host's is its
  attestation that it hosts the `App`.
* The `Contract` is the host's attestation, not a delegation of the host's powers. Its authority
  is walked from the `App` to the host, where the `hosted_app` rule ends it: the `Contract` lets a
  `Node` find the `App`'s host and admit a relay for the `App`, and it never lets the `App` act as
  the host ([`Contract`](../core-definitions/contract.md)).
* The `Contract` is signed when the `App` registers. `apphost.register` files a registration
  request in [SwarmState](user-and-swarm.md#what-a-swarm-is) for the host. Once an approver that
  auth allows approves it ([Node Policies, Answering requests](node-policies.md#answering-requests)),
  the host mints an `Identity` and signs the `Contract` in one step. The `Contract` names the
  request as its `RequestID` and is the result of the request. On a `Node` no
  [`User`](../core-definitions/user.md) has claimed, SwarmState holds no request: the host mints the
  `Identity` and signs the `Contract` at once when `register_self_approve` is on, and declines the
  registration otherwise. There is no second path — an `App` does not bring an `Identity` of its own
  to a `Node`. The host issues the same `Contract` to its manager
  ([`sys.register_manager`](../protocols/sys/ops/sys.register_manager.md)), and to each mailbox and
  MCP agent it creates ([Mailbox Hosting](mailbox-hosting.md#hosting)).
* The `Contract` lasts 10 years from the registration, and nothing renews it. Its readers check
  the host's membership rather than the expiry: a `claimed` `Node` takes no host that is no current
  member as a candidate, and accepts no relay from it
  ([Authorizing the relay](#authorizing-the-relay)).
  [`apphost.withdraw_hosted_app`](../protocols/apphost/ops/apphost.withdraw_hosted_app.md) takes
  it back on one `Node` before its end.
* The `Contract` is what makes an `App` addressable. An `Identity` no `Contract` names is an
  `Identity` no `Node` relays for, and a `Query` addressed to it resolves to no host.
* The `Contract` carries the `hosted_app` `Permit` and grants nothing else. An `App` that needs
  another `Permit` asks the swarm for it with
  [`apphost.request_contract`](../protocols/apphost/ops/apphost.request_contract.md).
* An `App` hosted on several `Nodes` holds a `Contract` from each. The `Identities` are distinct —
  a `Node` assigns its own — so an `App` on two `Nodes` is two `Identities`, never one reachable at
  two places.

## Resolving the host

* A `Node` routing a `Query` whose `Target` is an `App` searches the `Contracts` it holds for the
  `hosted_app` `Contracts` whose `Subject` is the `Target`, and takes each `Issuer` as a `Node`
  hosting the `Target`. Those `Nodes` are the relay candidates.
* A `claimed` `Node` ([User and Swarm](user-and-swarm.md)) keeps as candidates only the
  `Issuers` that are current members of its
  [`Local Swarm`](../core-definitions/local-swarm.md). An `Issuer` the `User` expelled, or whose
  Membership expired, is no candidate, so the `Node` does not link to it for this
  `Query`. A `Node` that is not `claimed` keeps every `Issuer`. A `Node` is never its own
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
  SwarmState delivers the `hosted_app` `Contracts` of the `Apps` every member hosts ([Reach](#reach)). A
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
* The permission resolves through the `hosted_app` `Contract` the relaying `Node` issued to the
  `Caller`. The `Node` asks
  [`mod.apphost.hosted_app_action`](../protocols/apphost/types/mod.apphost.hosted_app_action.md)
  with the `Caller` as actor and the relaying `Node` as `Host`. The walk starts at the `Caller`,
  takes the `Contract` whose `Subject` is the `Caller`, and continues at its `Issuer`; the rule
  allows when that `Issuer` is the relaying `Node`. The rule never answers for the `Caller` itself,
  so a relay rests on a `Contract` that both the host and the `App` signed, and on nothing else.
* A `Node` that holds no such `Contract` for the `Caller` refuses the relay, after the wait below
  where the wait applies. Holding one is what distinguishes a `Caller` a `Node` will carry from one
  it will not.
* A `claimed` `Node` that holds no such `Contract` when a member's relay arrives waits up to 5 s for
  one. SwarmState can deliver it after the relayed `Query`: an `App` that registers on a member and
  at once calls an `App` on another member reaches that member before its `hosted_app` `Contract`
  does. The `Node` re-evaluates the relay after each `Contract` it indexes during the wait, and
  routes the `Query` as soon as one permits it. When the wait ends, it refuses the relay with the
  refused code (`1`).
* The membership check refuses a relaying `Node` before any `Contract` is read, and that refusal
  never waits.
* A `Node` that holds no such `Contract` when the relay arrives refuses it at once, with no wait,
  when the `Node` is not `claimed` or the `Caller` is the `User`, the `Node` itself or a member of its
  `Local Swarm`. A `Node` that is not `claimed` follows no SwarmState, so no `hosted_app` `Contract`
  that the relaying `Node` issued reaches it during a wait. A `Node` never indexes a `hosted_app`
  `Contract` whose `Subject` is its `User`, the `Node` itself or a member ([Reach](#reach)), so no
  such `Contract` can arrive.
* A `Node` that already holds a `hosted_app` `Contract` the relaying `Node` issued to the `Caller`
  refuses at once, with no wait, a relay that no `Contract` it holds permits. The held `Contract`
  counts whether it is active, withdrawn
  ([`apphost.withdraw_hosted_app`](../protocols/apphost/ops/apphost.withdraw_hosted_app.md)) or
  expired. That `Contract` already arrived, so SwarmState has nothing left to deliver and a wait
  would end in the same refusal. A `hosted_app` `Contract` another `Node` issued to the `Caller`
  does not end the wait: it is not the `Contract` the relay needs, and that `Contract` can still be
  in flight.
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
| route not found | `App` not registered on its host, removed, unknown, its `hosted_app` `Contract` not held by the `Node` yet, or every host a former member | discover again, or stop |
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
  host. A host adds the `hosted_app` `Contract` of each `App` it hosts to its own SwarmState when it
  indexes it, at registration. Every member pulls what it lacks from the peers it is linked to, so a
  `Contract` reaches the whole `Swarm` without the `Node` linking to the host. A new member learns
  the `Apps` of the whole `Swarm` from the first peer it follows, before it links to their hosts.
* A `hosted_app` `Contract` carries one `Permit` for `mod.apphost.hosted_app_action`, with
  `Delegation` 0 and no constraints, and nothing else. Routing finds an `App`'s hosts by that
  `Permit`, so every `hosted_app` `Contract` routes.
* SwarmState admits a `hosted_app` `Contract` only when both signatures verify and its `Issuer` is
  a member of the `Swarm`. It rejects one whose `Subject` is the `User` or its own `Issuer`, and
  any `Contract` that carries the `Permit` beside another, with a `Delegation` above 0 or with
  constraints ([user, Admission](../protocols/user/README.md#admission)). Admission reads no clock
  and no expulsion, so every `Node` keeps the same set.
* A `Node` indexes a `hosted_app` `Contract` for routing only when it passes one admission rule:
  * its `Issuer` is the `Node` itself or a member of the `Node`'s
    [`Local Swarm`](../core-definitions/local-swarm.md), and an expelled `Node` is not a member;
  * its `Subject` is not the `Node` itself, its `User` or a member of its `Local Swarm`;
  * the `Issuer` signature and the `Subject` signature verify;
  * it has not expired.
* The rule holds on every path into the index: a `Contract` SwarmState delivers, a `Contract` the
  `Node` signs for an `App` it hosts, and a `Contract` the `Node` reads again from its own storage
  when it rebuilds its index. A rebuilt index therefore holds no `Contract` whose `Issuer` has been
  expelled.
* No `Node` makes the `User`, itself or another member its `App`. The `Subject` rule above is what
  keeps a `Node` from relaying as one of them: once the host is the `Issuer`, a `Node` that holds
  the `User`'s key could otherwise sign a `hosted_app` `Contract` to the `User` and relay as the
  `User`. A `Node` relays for no `Identity` but the `Apps` it hosts.
* An unrelated `App` acquires no route by itself: the `Issuer` of a `hosted_app` `Contract` is a
  member that signed it, so only a host in the `Swarm` makes an `App` reachable.
* The reach of an `App` `Identity` is therefore the `Swarm` its host belongs to. In a
  [`Local Swarm`](../core-definitions/local-swarm.md) that `Swarm` is one `User`'s own `Nodes`: an
  `App` addresses its counterpart on any of them, and an `App` outside the `Swarm` addresses none.

## Upgrade

* A `Node` of an earlier release gave each `App` a relay `Contract` in the other direction: the
  `App` was the `Issuer`, the `Node` the `Subject`, and the `Permit` was
  `mod.nodes.relay_for_action`. This release reads no such `Contract`. They stay in storage, grant
  nothing and lapse at their 10-year end.
* No `Contract` is migrated. `Apps`, mailboxes and MCP agents registered before the upgrade are
  reached by no `Node` and hold no hosting standing. Register each `App` again with
  [`apphost.register`](../protocols/apphost/ops/apphost.register.md), and create each mailbox and
  agent again: each gets a new `Identity` and a new token.
* A `Node` of the earlier release and a `Node` of this release do not relay for each other's
  `Apps`, so a `Swarm` upgrades all its `Nodes`.
