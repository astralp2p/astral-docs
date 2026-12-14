# mod.user.decline

The unsigned body of an answer of no to a stored request. Issuer signs it.
Wrap it in [`mod.user.signed_decline`](mod.user.signed_decline.md) before
storing or propagating it.

A decline answers a request of any kind, a join request included. It is a trace,
not a lock, and it grants nothing. It does not change the request's status
([`mod.user.request_status`](mod.user.request_status.md)): a result for the same
request still counts after it, and a contract that both parties signed keeps its
authority. A decline does not end a
[`user.join`](../ops/user.join.md) or an
[`apphost.request_contract`](../../apphost/ops/apphost.request_contract.md) that
waits for the request's result. An app request is the exception: its host acts
on a decline whose issuer may answer the request, and writes a
[result](../../apphost/types/mod.apphost.custom_request_result.md) that ends the
request as declined. A contract is taken back only by expelling a
party in its chain, or when it expires.

[`user.answer_request`](../ops/user.answer_request.md) signs a decline with this
node's key, or with the user key when the caller names `as=user`, once auth
allows the caller the approve action of the request's kind, as for an approval.
This node's decline ends its automatic answer to the request, and a decline
whose Issuer is the user ends the automatic answer of every node.

SwarmState admits a decline whose issuer is the user or a member of the swarm.

## Fields

* Issuer (identity) – Identity that answers and signs the decline.
* RequestID (object_id) – Entry ID of the stored signed request it answers: a
  [`mod.user.signed_contract_request`](mod.user.signed_contract_request.md),
  [`mod.user.signed_join_request`](mod.user.signed_join_request.md),
  [`mod.user.signed_expel_request`](mod.user.signed_expel_request.md),
  [`mod.apphost.signed_register_identity_request`](../../apphost/types/mod.apphost.signed_register_identity_request.md) or
  [`mod.apphost.signed_custom_request`](../../apphost/types/mod.apphost.signed_custom_request.md).
  It is not the ID of the unsigned request body.

The signable text is one ASCII line:

```
<issuer> declines request <request id>
```

A missing RequestID shows as `none`.

## Example

```json
{
  "Type": "mod.user.decline",
  "Object": {
    "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "RequestID": "data1eotsgeey6k7os9bhn5c6aow7rqf7jqmayqyq87bwpfatmo7e8mdcp"
  }
}
```
