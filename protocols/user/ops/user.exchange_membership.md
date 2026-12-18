# user.exchange_membership

Exchange memberships with this node. The caller sends its own membership, a [`mod.auth.signed_contract`](../../auth/types/mod.auth.signed_contract.md), as the only input object. This node adds it to SwarmState as it adds every entry, by its signatures and its anchor ([user, Admission](../README.md#admission)), when it is a membership whose subject is the caller. This node ignores any other contract, so the exchange carries no other contract into the set. Then this node answers its own membership, its active contract.

[`user.introduce`](user.introduce.md) runs this exchange, so two members that no member links hold each other's membership and follow each other's SwarmState. A membership the set does not admit, such as one of another user, is not stored, and the authorization refuses the caller. A membership that a manager node issued is stored only when this node holds the Membership of that manager node from the user. The exchange is a query the caller makes, and no push.

The operation accepts a query from the network. Right after a start, it answers once this node has loaded its SwarmState and its active contract. The caller sends its membership within 5 seconds of the query; otherwise the operation ends with no answer.

## Authorization

Asks [`mod.user.see_swarm_action`](../types/mod.user.see_swarm_action.md)`{}` for the whole swarm, after it adds the caller's membership and before it answers its own membership. If no row passes, it returns `error_message` `not permitted`.

| Module | Who passes? |
|--------|-------------|
| user | `actor` holds [`SwarmMemberRole`](../../user/types/mod.user.swarm_member_role.md) |
| apphost | `EntryConcernsApp(EntryID, actor)` |

## Arguments

* in (string) – Optional input stream format (e.g. `json`).
* out (string) – Optional output stream format (e.g. `json`).
* (stream) – The caller's membership, one `mod.auth.signed_contract`.

## Returned objects

The operation returns one of:
* An `error_message` reading `not permitted` if this node does not count the caller as a member once it has read its membership.
* An `error_message` reading `no active contract` if this node has no active contract.
* This node's membership, a `mod.auth.signed_contract`.
* No answer if the first input object is not a `mod.auth.signed_contract`, or if the caller sends nothing within 5 seconds.

## Examples

```shellsession
$ astral-query 03b1...:user.exchange_membership -in json -out json < my-membership.json
{"Type":"mod.auth.signed_contract","Object":{"Contract":{"Issuer":"0282...","Subject":"03b1...","Clauses":[...],"ExpiresAt":"2027-12-16T00:00:00Z","RequestID":null},"IssuerSig":{...},"SubjectSig":{...}}}
```
