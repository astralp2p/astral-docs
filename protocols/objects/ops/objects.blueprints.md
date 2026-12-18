# objects.blueprints

Stream every registered type name in dependency order: compile-time prototypes first, then runtime blueprints topologically sorted by reference. Each name is sent as a `string8` object; the stream is terminated by an `eos` object.

## Authorization

Asks [`mod.objects.read_blueprint_action`](../types/mod.objects.read_blueprint_action.md)`{}` before it streams the type names. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| objects | `actor == Node` |
| apphost | `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |

## Arguments

* out (string8) – Output format.

## Returned objects

The operation returns one of:
* An `error_message` object if sending a name fails.
* A stream of `string8` objects (one per registered type name) followed by an `eos` object.

## Examples

```shellsession
$ astral-query objects.blueprints -out json
{"Type":"string8","Object":"bool"}
{"Type":"string8","Object":"string8"}
{"Type":"string8","Object":"ack"}
{"Type":"string8","Object":"object_id.sha256"}
{"Type":"eos","Object":null}
```
