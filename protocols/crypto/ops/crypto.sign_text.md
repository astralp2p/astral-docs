# crypto.sign_text

Sign a text message with a private key held by the node, or through the app that holds a [`crypto.register_signer`](crypto.register_signer.md) binding for the key. The signer key defaults to the caller's identity; pass `key` (or send a `mod.crypto.public_key` on the stream) to select a different public key.

A local private key signs first. A signature from a binding may wait for a person to approve it, for up to `signer_timeout` (`crypto.yaml`, default 5 minutes).

Signing under the caller's own identity asks no action. Signing under any other key asks
[`mod.shell.sudo_action`](../../shell/types/mod.shell.sudo_action.md) for the
identity that key belongs to; without it the operation answers `cannot sign with
another identity's key`. The node allows that action to an identity for itself, and to the
node's [manager](../../sys/README.md#manager) for the node, on a query that originates on this node.
No chain root answers it, so no contract grants it, and for any other key only the external authority can allow a caller to
sign. The node's own key is refused to a caller that
arrives as the node and answers `cannot sign with the node's key`; the manager, or a caller
the external authority allows to act as the node, signs under it. The check runs on
every frame, because the channel loop rebinds the signer key mid-stream.

## Arguments

* text (string) – The text to sign. If set, the text is signed immediately and the result returned.
* key (string) – Text-encoded `mod.crypto.public_key` selecting the signing key. Defaults to the caller's identity.
* scheme (string) – Signature scheme. Defaults to `bip137`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – Optionally, a `mod.crypto.public_key` to set/replace the signer key (server responds with `ack`), followed by a `string8` or `string16` containing the text to sign.

## Returned objects

An input of an unexpected type is answered with an `error_message` and the exchange continues. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not. The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query arrived over a link, before any input is read.
* An `error_message` object if the key cannot be decoded, no signer is available for the scheme, or signing fails.
* An `ack` object acknowledging each `mod.crypto.public_key` sent on the stream.
* A `mod.crypto.signature` object for each text signed.
* An `eos` object answering an explicit `eos` input.

## Examples

```shellsession
$ astral-query crypto.sign_text -text "hello world" -out json
{"Type":"mod.crypto.signature","Object":{"Data":"H+d3VDEwVfpzQ6Onkq/rYV1Mz/ljt+T/DbMb3gg+iyBnOczabFybkOcypDKhDppsI8+y0jTBlItao84Qf29Rmr8=","Scheme":"bip137"}}
```

```shellsession
$ echo '{"Type":"string8","Object":"hello world"}' | astral-query crypto.sign_text -scheme bip137 -in json -out json
{"Type":"mod.crypto.signature","Object":{"Data":"H+d3VDEwVfpzQ6Onkq/rYV1Mz/ljt+T/DbMb3gg+iyBnOczabFybkOcypDKhDppsI8+y0jTBlItao84Qf29Rmr8=","Scheme":"bip137"}}
```
