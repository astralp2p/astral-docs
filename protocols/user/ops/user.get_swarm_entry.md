# user.get_swarm_entry

Get entries of this node's SwarmState by ID. With `id`, the operation answers that entry. Without `id`, the operation reads `object_id.sha256` objects from the input stream until `eos` and answers one entry or one `error_message` for each ID, in order, as [`objects.load`](../../objects/ops/objects.load.md) does.

The caller must hold [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md). With `id`, the operation authorizes that entry, with `EntryID` set to it. Without `id`, it authorizes the whole swarm once, with `EntryID` nil, before it reads the IDs. A member and the user are allowed every entry. An app is allowed one entry at a time: the requests and answers that concern it and the contracts whose issuer or subject it is ([apphost, App requests](../../apphost/README.md#app-requests)), and no other entry. So an app reads with `id` only, one entry per call, and a read without `id` answers it `not permitted`. An app that asks for an ID the SwarmState does not hold is answered `not permitted` too.

A node that follows a peer with [`user.follow_swarmstate`](user.follow_swarmstate.md) reads each entry the peer lists and the node lacks with this operation, one `id` per call. [user, Synchronisation](../README.md#synchronisation) draws that pull as a diagram.

The operation answers only entries the SwarmState holds: entries this node has verified and admitted. It reads the SwarmState's index, never the files of the store. Right after a start, the operation answers once this node has loaded its SwarmState and its active contract: it waits for both before it authorizes the caller.

A SwarmState entry is one of these objects:

* a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md);
* a [`mod.user.signed_expulsion`](../types/mod.user.signed_expulsion.md);
* a request: `mod.user.signed_contract_request`, `mod.user.signed_expel_request`, `mod.user.signed_join_request`, `mod.apphost.signed_register_identity_request`, `mod.apphost.signed_app_request` or `mod.apphost.signed_app_group_join_request`;
* an app group, `mod.apphost.signed_app_group`;
* an answer: `mod.user.signed_approval` or `mod.user.signed_decline`;
* a proposal of a contract, `mod.user.signed_contract_proposal`, or a signature on one, `mod.user.contract_signature`.

## Authorization

Asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{EntryID}` for the entry `id` names, or `{}` for the whole swarm without `id`, before it answers. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

* id (object_id.sha256) – The entry to read. When omitted, the operation reads the IDs from the input stream.
* unparsed (bool) – When `true`, a binary input stream passes an object of a type this node has no blueprint for as raw bytes. JSON and text streams ignore it. Defaults to `false`.
* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – When `id` is omitted, a stream of `object_id.sha256` objects, one per entry to read. An explicit `eos` input is answered with a final `eos`; a stream ended by EOF is not.

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if the caller is not authorized.
* An `error_message` reading `swarm state entry not found` for an ID the SwarmState does not hold. The stream goes on with the next ID.
* An `error_message` reading `unexpected object: <type>` for an input object that is not an `object_id.sha256`. The stream goes on with the next input.
* The stored entry for each ID that the SwarmState holds: one object with `id`, otherwise one per streamed ID.
* An `eos` object answering an explicit `eos` input.

## Examples

```shellsession
$ astral-query user.get_swarm_entry -id data1... -out json
{"Type":"mod.user.signed_decline","Object":{"Decline":{"Issuer":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c","RequestID":"data1..."},"IssuerSig":{"Data":"MEUCIQDg+5p9aT4q2QzVKbS9N5wXYrFh3vUaQ7E2lY0bX9pSAiB7H1k=","Scheme":"asn1"}}}
```

Reading several entries, one of them absent:

```shellsession
$ printf '%s\n' '{"Type":"object_id.sha256","Object":"data1..."}' '{"Type":"object_id.sha256","Object":"data1..."}' '{"Type":"eos","Object":""}' | astral-query user.get_swarm_entry -in json -out json
{"Type":"mod.auth.signed_contract","Object":{...}}
{"Type":"error_message","Object":"swarm state entry not found"}
{"Type":"eos","Object":""}
```
