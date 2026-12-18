# crypto.public_key

Derive the public key for a private key passed via the input stream.

## Authorization

Asks no action: it is a pure function of the key the caller sends, and the node keeps no copy.

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – A `mod.crypto.private_key` object to derive the public key from.

## Returned objects

An input of an unexpected type is answered with an `error_message` and the exchange continues. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not. The operation returns one of:
* An `error_message` object if the key could not be decoded or no engine supports its type.
* A `mod.crypto.public_key` object containing the derived public key.
* An `eos` object answering an explicit `eos` input.

## Examples

```shellsession
$ echo '{"Type":"mod.crypto.private_key","Object":{"Key":"Yt+8a1q4XbPnGZsbT5gV/Sj5y4kCmWNL2L4y3rXh0vQ=","Type":"secp256k1"}}' | astral-query -eos crypto.public_key -in json -out json
{"Type":"mod.crypto.public_key","Object":{"Key":"AsnGhUaJDnfvxJzDOsMWP1vOgOGXcz3IbZx8lehe7sZY","Type":"secp256k1"}}
{"Type":"eos","Object":null}
```
