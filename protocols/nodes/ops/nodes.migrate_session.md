# nodes.migrate_session

Migrate an existing session onto a different link. Used to move traffic between links, e.g. to switch networks or shed pressure.

Without `start`, the operation is the responder side of a migration initiated
across the session's current [`Link`](../../../core-definitions/link.md).

## Authorization

With `start`: asks [`mod.nodes.manage_sessions_action`](../types/mod.nodes.manage_sessions_action.md)`{}` before it looks up the session or the link. Without `start` (the responder side): asks [`mod.nodes.migrate_session_action`](../types/mod.nodes.migrate_session_action.md)`{}` instead, before it looks up the session or the link. If no row passes, it returns `error_message` `not permitted`. Without `start`, after it finds the session and its link, it returns `error_message` `not permitted` unless the caller is that link's `RemoteIdentity` ([`mod.nodes.link_info`](../types/mod.nodes.link_info.md)); the session's `RemoteIdentity` ([`mod.nodes.session_info`](../types/mod.nodes.session_info.md)), which can name an app, does not pass in its place.

**[`mod.nodes.manage_sessions_action`](../types/mod.nodes.manage_sessions_action.md)**

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| nodes | `actor == Node` |

**[`mod.nodes.migrate_session_action`](../types/mod.nodes.migrate_session_action.md)**

| Module | Who passes? |
|--------|-------------|
| nodes | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |

## Arguments

* session_id (nonce64, required) – The id of the session to migrate.
* link_id (nonce64, required) – The id of the destination link.
* start (bool) – If true, drive the migration locally without expecting a signalling handshake (manual mode). Otherwise the operation negotiates the migration via `mod.nodes.migrate_signal` exchanges over the channel.
* out (string) – Output format hint for the channel (e.g. `json`).

## Returned objects

The operation returns one of:
* An `error_message` object if the caller is not permitted, the session or link cannot be found, the session is in an invalid state, or the session is already on the target link.
* An `ack` object when `start=true` and the manual migration completes successfully.
* A sequence of `mod.nodes.migrate_signal` objects (`switched`, then `done`) interleaved with peer signals (`ready`, `resume`) when running the negotiated handshake.

## Examples

```shellsession
$ astral-query nodes.migrate_session -session_id a1b2c3d4e5f60718 -link_id 7c1a93b50f2e4d18 -start true -out json
{"Type":"ack","Object":null}
```
