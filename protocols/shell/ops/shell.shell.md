# shell.shell

Open an interactive shell session on the node. The connection carries a line-oriented text protocol over the raw byte stream.

The caller must hold [`mod.shell.open_shell_action`](../types/mod.shell.open_shell_action.md). The node's user and the node hold it; a swarm manager and the node's manager do not. The query is rejected with the generic `Reject Code` `1` before it is accepted when the caller is not authorized, and a refused caller receives no bytes.

The `as` argument is gated by [`mod.shell.sudo_action`](../types/mod.shell.sudo_action.md) for the identity it names. The node allows the action to an identity for itself, so `as` may name the caller. The row that lets the node's [manager](../../sys/README.md#manager) act as the node names the manager, which holds no `mod.shell.open_shell_action` as itself, so no session of its own reaches this operation. A manager session on apphost IPC may route the query as the node, and the node holds the action. A name that does not resolve, or an identity the caller may not act as, ends the query before it is accepted: it is rejected with `Reject Code` `4` (internal error).

## Arguments

* as (string8) – Identity to run the session as, given as a hex public key or alias. Defaults to the caller's identity.

## Returned objects

The op accepts the query as a raw byte stream. No typed objects are exchanged; all interaction is line-oriented text over the raw connection. The session repeats these steps:

1. It writes the prompt, a [`mod.shell.prompt`](../types/mod.shell.prompt.md) rendered as `<GuestID>@<HostID>> ` with each identity shown by its display name in the node's directory.
2. It reads one line and splits it into words with shell quoting. A line with unbalanced quotes prints `quote mismatch`, and an empty line prints nothing.
3. The first word names an op and the remaining words are its arguments as `-name value` pairs. The session routes that query to the node as the session's identity and copies the raw stream in both directions until the op's response ends. The query carries the origin of the `shell.shell` query that opened the session. A command of a session opened over a link carries `network` origin. An op that refuses the `network` origin answers that command `origin not allowed: network`.
4. It prints `ok` after the op ends, or `error: <reason>` when the query cannot be routed.

The line `exit` ends the session. The session also ends when the connection closes or EOF is reached.

## Examples

```shellsession
$ astral-query shell.shell
alice@mynode> help
```
