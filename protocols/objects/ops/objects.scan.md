# objects.scan

Stream the ids of every object in a repository, optionally following live additions.

The caller must hold [`mod.objects.search_object_action`](../types/mod.objects.search_object_action.md) for the repository named by `repo`; the action names no object. The node's user, the node and a holder of the [swarm trusted member](../../user/types/mod.user.swarm_trusted_member_role.md) role, which a [swarm manager](../../user/types/mod.user.swarm_manager_role.md) also holds, pass it. A VFS identity passes it for an object its VFS holds. Any other identity passes it only through a signed contract that carries the action. The operation answers an `error_message` reading `not permitted` before any repository is opened when the caller is not authorized.

## Arguments

* repo (string8, required) – Repository to scan.
* follow (bool) – If true, keep the operation open and stream new ids as they are added.
* zone (zone) – Zone filter for the scan context. Defaults to all zones.
* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object if the repository is not found or the scan cannot start.
* A stream of `object_id.sha256` objects followed by an `eos` object (or kept open in `follow` mode).

## Examples

```shellsession
$ astral-query objects.scan -repo local -out json
{"Type":"object_id.sha256","Object":"data1aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}
{"Type":"object_id.sha256","Object":"data1bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"}
{"Type":"eos","Object":null}
```
