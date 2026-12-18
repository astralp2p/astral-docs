# nat.node_consume_hole

Hand a hole out of the local pool through a two-phase lock-then-take handshake. The node first removes the hole named by `pair` from its pool; if no hole with that nonce exists the operation fails. The role depends on `identity`: when `identity` is set the node acts as the initiator, opens `nat.node_consume_hole` on the named peer, locks the hole, and returns an `ack`; when `identity` is omitted the node acts as the responder and drives the exchange over the channel, receiving a `lock` `nat.consume_hole_signal`, replying `locked`, receiving `take`, replying `taken`, and finally returning the `nat.hole`. The operation fails if the hole is already locked by another consumer or the handshake does not complete.

## Authorization

With `identity` set (the initiator): asks [`mod.nat.punch_action`](../types/mod.nat.punch_action.md)`{}` before it resolves `identity` or takes the hole from the pool. With `identity` omitted (the responder): asks [`mod.nat.traverse_action`](../types/mod.nat.traverse_action.md)`{}` instead, before it takes the hole from the pool. If no row passes, it returns `error_message` `not permitted`. As the responder, when the caller is neither the active nor the passive identity of the hole named by `pair`, it puts the hole back in the pool and returns `error_message` `not permitted`.

**[`mod.nat.punch_action`](../types/mod.nat.punch_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nat | `actor == Node` |

**[`mod.nat.traverse_action`](../types/mod.nat.traverse_action.md)**

| Module | Who passes? |
|--------|-------------|
| nat | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

## Arguments

* pair (nonce64, required) – The nonce of the hole to consume.
* identity (string8) – When set, the peer to coordinate with, given as a hex public key or a name resolved via the directory; the node then acts as initiator. When omitted, the node acts as responder.

## Returned objects

The operation returns one of:
* An `error_message` object if the caller is not authorized, the hole does not exist, is busy, `identity` cannot be resolved, or the handshake fails.
* An `ack` object when `identity` was set and the hole was locked successfully.
* A single `nat.hole` object when `identity` was omitted and the responder handshake completed. In the responder role the node also exchanges `nat.consume_hole_signal` control messages with the caller over the channel.

## Examples

```shellsession
$ astral-query nat.node_consume_hole -pair 3fa1c0de9b7e0011 -identity 02c4d3b2a1908f7e6d5c4b3a29180706f5e4d3c2b1a09f8e7d6c5b4a39281706f5 -out json
{"Type":"ack","Object":null}
```
