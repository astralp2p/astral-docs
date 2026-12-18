# shell

The `shell` protocol provides an interactive command-line interface to the node over a raw byte stream. Opening a session requires [`mod.shell.open_shell_action`](types/mod.shell.open_shell_action.md), which the node's user and the node hold. Sessions run as the caller's identity by default; the `as` argument names another identity, gated by [`mod.shell.sudo_action`](types/mod.shell.sudo_action.md), which an identity holds for itself and the node's [manager](../sys/README.md#manager) holds for the node on a local query.

`shell.shell` opens an interactive session. `shell.spec` streams `routing.op_spec` objects describing the ops registered under the shell module.

`shell.spec` asks no action: it lists op names and their arguments and changes no state.

The session renders its prompt, a [`mod.shell.prompt`](types/mod.shell.prompt.md), as text and exchanges no typed objects.
