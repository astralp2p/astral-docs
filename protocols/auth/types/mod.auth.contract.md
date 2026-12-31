# mod.auth.contract

A grant from one identity (the issuer) to another (the subject), giving
the subject a set of roles and actions on the issuer's behalf until a given
expiry time. A contract on its own carries no signatures; once signed by
the issuer and the subject it becomes a `mod.auth.signed_contract` and can
be indexed by the `auth` module. A contract carries authority only when both
signed it ([Authority](../README.md#authority)).

## Fields

* Issuer (identity) – Identity granting the clauses.
* Subject (identity) – Identity receiving the clauses.
* Clauses ([mod.auth.clause](mod.auth.clause.md)) – List of clauses granted by this contract. A clause names a role, at `Delegation` 0, or an action ([auth, Kinds of type](../README.md#kinds-of-type)).
* ExpiresAt (time) – Time at which the contract stops being active.
* RequestID (object_id, optional) – Entry ID of the stored request this
  contract answers: a
  [`mod.user.signed_contract_request`](../../user/types/mod.user.signed_contract_request.md)
  for the contracts that carry out a contract request, a
  [`mod.user.signed_join_request`](../../user/types/mod.user.signed_join_request.md)
  for the membership of a joiner, or a
  [`mod.apphost.signed_register_identity_request`](../../apphost/types/mod.apphost.signed_register_identity_request.md)
  for the hosting contract of a registered app. It is the ID of the signed request
  as stored, not of the unsigned body. `null` when the contract answers no
  request, for example a membership the user key signs directly. The field
  only links the contract to its request: it adds no authority and never
  redirects the walk of authority, which continues at the issuer. A contract
  that names a request and has the identity the request is for as its subject
  is the request's result
  ([`mod.user.request_status`](../../user/types/mod.user.request_status.md)).

Fields encode in order, without tags. RequestID comes last, so the earlier
fields keep their offsets.

A contract grants a role if one of its clauses names the role's object type. It
grants an action if one of its clauses matches the action's object type and the action's
constraint evaluation (if any) accepts the clause's `Constraints` bundle.

A contract grants only when it has valid signatures of both the issuer and the subject,
and only as far as the walk from its issuer reaches an authorizer that allows the role, or a
[chain root](../README.md#chain-roots) or an external authority that allows the action ([auth, Authority](../README.md#authority)). The user's own
powers are decided by authorizers of the modules, not by a contract: the user alone expels
([`mod.user.expel_node_action`](../README.md#user-and-swarm)) and acts as itself
([`mod.shell.sudo_action`](../../shell/types/mod.shell.sudo_action.md)). No contract
carries either, since no chain root answers either and both are
[reserved](../README.md#reserved-types), and none carries it for the node: the
node's manager acts as the node through a row of the sys module. No node relays as the user
([App Routing, Reach](../../../topics/app-routing.md#reach)). A contract's
`RequestID` adds no authority.

The signable form of a contract is one printable ASCII line of at most 217
bytes (`MaxContractTextLen`), used when signing with text-only schemes (e.g.
`bip137`):

```
<issuer> grants <subject> <actions> depth <d> until <YYYY-MM-DD hh:mm:ss>
```

* `<actions>` lists the distinct types of the clauses, in clause order and
  separated by `,`, each by its word:
  * the type's word, when it declares a valid one. A valid word is 1
    to 17 bytes of `a`–`z` and `_`;
  * otherwise `<module>.<name>`, for an action type `mod.<module>.<name>_action`
    whose module and name are each 1 or more bytes of `a`–`z`, `0`–`9` and `_`,
    for example `vfs.read` for `mod.vfs.read_action`.
* A type with neither word is counted but not named. The swarm roles declare a word each:
  `member` for `mod.user.swarm_member_role`, `manage_user_data` for
  `mod.user.swarm_trusted_member_role` and `manage_swarm` for `mod.user.swarm_manager_role`.
  `mod.apphost.app_group_member_role` declares `app_group_member`.
  The hosted roles declare none, so they are counted and not named. The words are taken
  in order, and a word is shown when the whole line, with that word, every
  earlier word and the `+<n>` suffix for the types left out after it, is at
  most `MaxContractTextLen` bytes. The first word that does not fit ends the
  list: no later word is shown, even one that would fit. The list shown is
  the longest prefix of the words in which each word fits this way.
* When a type is not shown, the list ends with `+<n>`, the number of
  distinct types not shown, so every type is counted. The suffix is
  `,+<n>` after a shown word, and `+<n>` when no word is shown. A contract
  without clauses shows `none`.
* `<d>` is the largest `Delegation` among the clauses. The time is ExpiresAt
  in UTC, to the second; a fraction of a second is dropped.
* Constraints are not shown: they only narrow a clause. The text therefore never
  shows a grant narrower than the one signed.

A text-only signer signs the line after a 23-byte commitment,
`[<20 base64 characters>] `: the first 15 bytes of the contract's object ID
hash, in standard base64. The signed line is therefore at most 240 bytes, which
a Coldcard signs ([coldcard](../../coldcard/README.md)), whatever the contract
holds. The commitment binds everything else, RequestID included. Binary schemes
(e.g. `asn1`) sign the contract's object ID.

A Membership, which carries only role clauses, reads:

```
<issuer> grants <subject> member,manage_user_data depth 0 until 2027-11-25 10:00:00
```

## Example

```json
{
  "Type": "mod.auth.contract",
  "Object": {
    "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "Clauses": [
      { "Type": "mod.user.swarm_member_role", "Delegation": 0 }
    ],
    "ExpiresAt": "2027-05-27T12:00:00+02:00",
    "RequestID": null
  }
}
```
