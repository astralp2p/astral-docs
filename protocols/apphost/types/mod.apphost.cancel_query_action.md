# mod.apphost.cancel_query_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to
cancel a query that another identity launched. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`apphost.cancel`](../ops/apphost.cancel.md) asks it for the session's authenticated identity
when the session does not own the query. A session cancels the queries it launched without it.

It is allowed for the node's user and for the node, and for the node's
[manager](../../sys/README.md#manager) when the query originates on this node. No other identity
holds it.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.
* QueryID (nonce64) – The nonce of the query to cancel.

In JSON the embedded check's fields appear directly in the `Object` value, beside `QueryID`, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.apphost.cancel_query_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "QueryID": "a3f1c2d4e5b6f708"
  }
}
```
