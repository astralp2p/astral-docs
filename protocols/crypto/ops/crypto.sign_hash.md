# crypto.sign_hash

Sign a hash with a private key held by the node, or through the app that holds a [`crypto.register_signer`](crypto.register_signer.md) binding for the key. The signer key defaults to the caller's identity; pass `key` (or send a `mod.crypto.public_key` on the stream) to select a different public key.

A local private key signs first. A signature from a binding may wait for a person to approve it, for up to `signer_timeout` (`crypto.yaml`, default 5 minutes).

## Authorization

Signing under the caller's own key: asks nothing. Signing under another identity's key: asks [`mod.shell.sudo_action`](../../shell/types/mod.shell.sudo_action.md)`{AsID}`, with `AsID` the identity the key belongs to, before each signature. If no row passes, it returns `error_message` `cannot sign with another identity's key`. The check runs before every signature, because the channel loop rebinds the signer key mid-stream. A caller that arrives as the node is refused the node's own key with `error_message` `cannot sign with the node's key`. A query that arrived over a link gets `error_message` `origin not allowed: network` before any input is read.

| Module | Who passes? |
|--------|-------------|
| auth | `!AsID.IsZero() && actor == AsID` |
| sys | `actor == Manager && AsID == Node && IsLocalQuery(ctx)` |

## Arguments

* hash (string) – Hex-encoded hash to sign. If set, the hash is signed immediately and the result returned.
* key (string) – Text-encoded `mod.crypto.public_key` (e.g. `secp256k1:02ab...`) selecting the signing key. Defaults to the caller's identity.
* scheme (string) – Signature scheme. Defaults to `asn1`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – Optionally, a `mod.crypto.public_key` to set/replace the signer key (server responds with `ack`), followed by a `mod.crypto.hash` to sign.

## Returned objects

An input of an unexpected type is answered with an `error_message` and the exchange continues. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not. The operation returns one of:
* An `error_message` object reading `origin not allowed: network` if the query arrived over a link, before any input is read.
* An `error_message` object if the key cannot be decoded, no signer is available for the scheme, or signing fails.
* An `ack` object acknowledging each `mod.crypto.public_key` sent on the stream.
* A `mod.crypto.signature` object for each hash signed.
* An `eos` object answering an explicit `eos` input.

## Examples

```shellsession
$ astral-query crypto.sign_hash -hash 9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08 -out json
{"Type":"mod.crypto.signature","Object":{"Data":"MEYCIQDJ1xPxQO1Mnv2l5z3reHcBj8FtVfp+jKL6aXSbhAzTmAIhAMFZnUnPVqraUY0iigrOK5oyCd84y8wNHzdVOo3BC5s7","Scheme":"asn1"}}
```

```shellsession
$ echo '{"Type":"mod.crypto.hash","Object":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"}' | astral-query crypto.sign_hash -scheme asn1 -in json -out json
{"Type":"mod.crypto.signature","Object":{"Data":"MEYCIQDJ1xPxQO1Mnv2l5z3reHcBj8FtVfp+jKL6aXSbhAzTmAIhAMFZnUnPVqraUY0iigrOK5oyCd84y8wNHzdVOo3BC5s7","Scheme":"asn1"}}
```
