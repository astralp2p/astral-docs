# user.bootstrap

Claim this node, which has no active contract, for a user in one call. The user's key is derived
from BIP-39 words along the path `m/1791'/0'/0'/0/0`, the path a Coldcard
derives its Astral key on. The words arrive in the input stream, or the node
generates 24 words when `generate` is set. With `key`, the node reads no words
and the user is the identity `key` names. The node signs the claim
contract as the user, with the derived key held in memory, and as itself. The
node then validates the Membership, stores and indexes the user's private key,
stores the words as a [`mod.user.mnemonic`](../types/mod.user.mnemonic.md),
stores the contract, and sets the Membership as the active contract.
Last, the node issues
an access token for the user. The reply is a
[`mod.user.bootstrap_result`](../types/mod.user.bootstrap_result.md).

`user.bootstrap` is the one-call form of [node setup](../../../topics/user-and-swarm.md#one-call). The claim
is one contract from the user to this node: a
[Membership](../README.md#memberships) that carries the
[`mod.user.swarm_member_role`](../types/mod.user.swarm_member_role.md) and
[`mod.user.swarm_manager_role`](../types/mod.user.swarm_manager_role.md) clauses
([Powers](../README.md#powers)), each with `Delegation` 0 and no constraints, and no `RequestID`. It
expires 365 days after the call. The node signs it inside the operation and
never through [`auth.sign_contract`](../../auth/ops/auth.sign_contract.md). A
node restored from the words gets the same contract.

The node refuses the query in these cases, in this order:

* The query's origin is `network`, `mcp` or any origin other than local:
  answered with an `error_message` reading `origin not allowed: <origin>`.
* The node has an active contract: answered with an `error_message` reading
  `node already claimed`.
* The caller is not authorized: answered
  with `not permitted`. A local caller that presents no identity
  is rewritten to the node's identity. The manager calls with its App token.

The node signs the claim contracts as the node, whether the caller is the node
or the manager. A user the node has had claims it again once its contract has
expired or is cleared.

With `key`, the node claims itself for the user that `key` names. It reads no
words, derives no key and stores no key and no words. It signs the claim
contracts as the user through the signer that holds the user's key:

* A key that the node indexes signs at once, so the node or the manager may
  claim the node again for that user.
* A key that a signer holds, registered with
  [`crypto.register_signer`](../../crypto/ops/crypto.register_signer.md), such
  as a [Coldcard](../../coldcard/README.md)'s, signs the contract after the
  device asks for a press: one press. The call waits for the press, 5
  minutes by default (`signer_timeout` in `crypto.yaml`), and does not retry. A
  press that does not come, or a declined one, answers an error, stores no
  contract and leaves the node `unclaimed`.

`key` excludes `generate` and `passphrase`: a call that names them with `key`
is answered `key excludes generate and passphrase`. The reply holds `key` as its
`Identity` and an empty `Mnemonic`.

The words never appear in a log line. Without `key`, the node stores the words, generated or
sent, as a [`mod.user.mnemonic`](../types/mod.user.mnemonic.md) in its default
repository, so the user can back them up later with
[`user.mnemonic`](user.mnemonic.md). The passphrase is never stored. A repeat
bootstrap of the same user keeps one stored record. The stored words are not a
user asset and never sync to other nodes of the swarm;
[`user.forget_mnemonic`](user.forget_mnemonic.md) deletes them. Words the caller
sends never appear in a reply. Generated words appear in one reply only.

The access token authenticates an [apphost](../../apphost/README.md) session as
the user, and expires 365 days after the call. The node answers the token to
the node and to the manager alike. The token is the claiming app's credential
as the user: once the node is claimed, a session without a token reaches only
the operations `gate.tokenless` lists ([Gate](../../apphost/README.md#gate)).

The default gate admits `user.bootstrap` on an `unclaimed` node from a session
with a token, and refuses it on a `fresh` node and from a session without a
token.

Nothing changes on the node before the user signed the claim contract
and the Membership is validated. A failure
after the user's private key is stored leaves the node without an active contract and
holding the key; a repeat call with the same words completes the claim. The node keeps the
user's private key after the claim. A failure to issue the access token leaves
the node claimed.

## Authorization

Asks [`mod.user.claim_node_action`](../types/mod.user.claim_node_action.md)`{}` before it reads the words or claims the node. If no row passes, it returns `error_message` `not permitted`. A query whose origin is not local is answered `origin not allowed: <origin>` before the ask.

| Module | Who passes? |
|--------|-------------|
| user | `actor == Node` |
| sys | `actor == Manager && IsLocalQuery(ctx)` |

## Arguments

* generate (bool, optional) – When true, the node generates 24 words from 256
  bits of entropy and reads no input. Defaults to false. Excluded by `key`.
* passphrase (string, optional) – BIP-39 passphrase of the seed. Defaults to
  empty. Excluded by `key`.
* key (identity, optional) – Key mode: the user the claim names. The node reads
  no words, and a signer that holds the key signs the claim. Excludes `generate`
  and `passphrase`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – Without `generate` and without `key`: one `string16` holding the
  BIP-39 words, separated by whitespace.

## Returned objects

The query is answered with the `error_message` named in the cases above.
Otherwise the operation returns one of:
* A `mod.user.bootstrap_result` once the node is claimed. Its `Mnemonic` holds
  the generated words, and is empty when the caller sent the words or named a
  `key`. Its `Token` holds the user's access token.
* An `error_message` reading `invalid mnemonic` or
  `mnemonic must be 12, 15, 18, 21, or 24 words` if the words are not valid
  BIP-39 words.
* An `error_message` reading `key excludes generate and passphrase` if the
  query names `key` with `generate` or `passphrase`.
* An `error_message` reading `no signing scheme available for key secp256k1:<hex>: …`
  if `key` is given and no signer holds the key: the node indexes no
  `mod.crypto.private_key` for it and no `crypto.register_signer` binding holds
  it.
* An `error_message` carrying the signer's own reason if the signer refuses a
  claim contract or does not answer in time, such as a press declined on the
  device.
* An `error_message` reading `user key derivation requires the bip137sig module`
  if the node runs without the `bip137sig` module. Key mode needs no such
  module.
* An `error_message` reading `the node has an active contract` if another
  claim completes after this query is accepted and before this claim.
* An `error_message` if the input is missing or is not a `string16`, or if word
  generation, signing or storage fails.
* An `error_message` if the access token cannot be issued. The node is claimed.

## Examples

```shellsession
$ astral-query user.bootstrap -generate true -out json
{"Type":"mod.user.bootstrap_result","Object":{"Identity":"02a1...","Mnemonic":"penalty stadium garlic ... rifle fitness garage","Token":"b9c2e1a3d4f5867a"}}
```

```shellsession
$ echo '{"Type":"string16","Object":"penalty stadium garlic ... rifle fitness garage"}' \
    | astral-query user.bootstrap -in json -out json
{"Type":"mod.user.bootstrap_result","Object":{"Identity":"02a1...","Mnemonic":"","Token":"b9c2e1a3d4f5867a"}}
```

```shellsession
$ astral-query user.bootstrap -key 02a1... -out json
{"Type":"mod.user.bootstrap_result","Object":{"Identity":"02a1...","Mnemonic":"","Token":"b9c2e1a3d4f5867a"}}
```
