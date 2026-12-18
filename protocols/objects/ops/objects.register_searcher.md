# objects.register_searcher

Register the caller as an external searcher. The module proxies `objects.search` calls back to the caller's identity until the registration's lease expires.

Registration is leased. The node clamps the requested `duration` to its
configured maximum and answers with the granted
[`mod.objects.registration_lease`](../types/mod.objects.registration_lease.md).
Repeating the op renews the caller's existing registration in place rather than
adding a second one, so a searcher renews by registering again. Expiry is
silent: an expired registration receives no further search calls and the node
sends the registrant no notice.

## Authorization

Asks [`mod.objects.register_searcher_action`](../types/mod.objects.register_searcher_action.md)`{}` before it registers the caller. If no row passes, it returns `error_message` `not permitted`. A query from the network is answered `origin not allowed: network` before the action is asked. The node passes a row as a caller but is answered `node identity cannot register as an external discoverer`. The node asks the same action for the searcher each time it routes a call to it, and removes a registration whose searcher no longer passes.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| objects | `actor == Node` |
| apphost | `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |

## Arguments

* in (string8) – Input format.
* out (string8) – Output format.
* duration (duration) – Requested lease lifetime. Defaults to 1 hour. The node clamps it to its configured maximum.

## Returned objects

The operation returns one of:
* An `error_message` object if the caller identity is missing/zero, the caller is the node itself, or the searcher cannot be added.
* A `mod.objects.registration_lease` object once the external searcher is registered, carrying the lease the node granted.

## Examples

```shellsession
$ astral-query objects.register_searcher -out json
{"Type":"mod.objects.registration_lease","Object":{"Duration":3600000000000,"ExpiresAt":"2026-07-29T07:00:00Z"}}
```

A request above the node's maximum is answered with the clamped lease, not an
error:

```shellsession
$ astral-query objects.register_searcher -duration 24h -out json
{"Type":"mod.objects.registration_lease","Object":{"Duration":21600000000000,"ExpiresAt":"2026-07-29T12:00:00Z"}}
```
