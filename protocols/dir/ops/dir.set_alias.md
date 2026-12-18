# dir.set_alias

Set or remove an alias for an identity.

## Authorization

Asks [`mod.dir.set_alias_action`](../types/mod.dir.set_alias_action.md)`{}` before it resolves `identity` and writes the alias, whether it sets or removes one. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| dir | `actor == Node` |
| sys | `actor == Manager` |

## Arguments

* identity (string8, required) – The identity to set the alias for, given as a
  hex public key or a name resolved via the directory.
* alias (string8, required) – The alias to set. To remove the existing alias,
  pass the argument with an empty value; omitting it is not the same and fails.

## Returned objects

The operation returns one of:
* An `error_message` object if `identity` does not resolve.
* An `error_message` object reading `missing identity` if `identity` resolves to
  the anonymous identity.
* An `error_message` object if there was an error.
* An `ack` object if the operation was successful.

A missing required argument is answered with an `error_message` reading
`argument required: <names>`, as for every [`Op`](../../../core-definitions/op.md).

## Examples

Set an alias:

```shellsession
$ astral-query dir.set_alias -identity 0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c -alias somealias -out text
#[ack] 
```

Remove it — the argument is present, its value empty:

```shellsession
$ astral-query dir.set_alias -identity 0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c -alias "" -out text
#[ack] 
```
