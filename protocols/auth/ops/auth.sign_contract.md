# auth.sign_contract

Co-sign a `mod.auth.contract` with the issuer's and subject's private keys
held by the node. The contract is read from the input stream and a
`mod.auth.signed_contract` carrying both signatures is returned.

A query whose origin is `network`, `mcp` or any origin other than local is
answered `origin not allowed: <origin>` before a contract is read. A command of a
[`shell.shell`](../../shell/ops/shell.shell.md) session carries the session's origin,
with the session's identity as the caller.

The operation asks no action of its own. It asks the signer rule of
[`crypto.sign_hash`](../../crypto/ops/crypto.sign_hash.md) for each party of each
contract: the party is the caller and is not the node, or the caller is another identity
for which [`mod.shell.sudo_action`](../../shell/types/mod.shell.sudo_action.md) is allowed
for the party. The node allows that action to an identity for itself alone and no contract
carries it, so only the external authority can allow a caller to sign for another party. The
issuer is checked first, then the subject. A refused issuer answers
`authorize issuer: ` followed by the reason. A refused subject answers
`authorize subject: ` followed by the reason. The reason is
`cannot sign with another identity's key`, or `cannot sign with the node's key`
for a caller that arrives as the node and names the node. A refused contract
reaches no key.

No contract passes without the signer rule, the node's own session included.
The node signs the claim contract of [node setup](../../../topics/node-setup.md)
inside [`user.bootstrap`](../../user/ops/user.bootstrap.md), with the user's key
and its own, and never through this operation.

The operation signs the clauses as the caller wrote them. A clause is valid only as a role at
`Delegation` 0 or as a grantable action ([auth, Kinds of type](../README.md#kinds-of-type)); a
contract with any other clause is refused when the node validates it and when it indexes it, so a
contract that carries one grants nothing.

An authorized contract is signed as the issuer, then as the subject. The node
must hold the private keys of both parties. A missing issuer key fails with:

```
sign as issuer: no signing scheme available for key secp256k1:<hex>: the node holds no usable private key for it; a key is held as an indexed mod.crypto.private_key object or on a connected signing device
```

`secp256k1:<hex>` is the issuer's public key. A missing subject key fails with
the same text after a `sign as subject: ` prefix in place of
`sign as issuer: `, naming the subject's public key.

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – `mod.auth.contract` objects to sign, one `mod.auth.signed_contract` or `error_message` returned per input; an object of another type is answered with an `error_message`. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not.

## Returned objects

A query whose origin is not local is answered `origin not allowed: <origin>`.
Otherwise the operation returns, per input, one of:
* An `error_message` reading `invalid contract` if the contract has no issuer
  or no subject.
* An `error_message` reading `authorize issuer: ` or `authorize subject: `
  followed by the reason, if the caller may not sign as that party.
* An `error_message` object if the contract cannot be decoded, signing fails,
  or either signature is already present on the contract.
* A `mod.auth.signed_contract` object containing the original contract and
  both signatures.
* An `eos` object answering an explicit `eos` input.

## Examples

```shellsession
$ echo '{"Type":"mod.auth.contract","Object":{"Issuer":"...","Subject":"...","Clauses":[{"Type":"mod.objects.read_object_action","Delegation":0}],"ExpiresAt":"2027-05-27T12:00:00+02:00"}}' \
    | astral-query -eos auth.sign_contract -in json -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
{"Type":"eos","Object":null}
```
