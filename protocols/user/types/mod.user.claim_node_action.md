# mod.user.claim_node_action

A [`mod.auth.check`](../../auth/types/mod.auth.check.md) requesting permission for the actor to give
a node that has no active contract its user. No chain root answers it, so a contract that names it grants only what the [external authority](../../auth/README.md#authority) allows its issuer ([auth, Chain roots](../../auth/README.md#chain-roots)).

[`user.bootstrap`](../ops/user.bootstrap.md) asks for it for the caller. [`user.join`](../ops/user.join.md)
asks for it for the caller too, unless the query is an invitation from a carrier
([`user.join`, Invitation](../ops/user.join.md#invitation)), which needs no action.

The action is passed for this node's own identity and for the node's
[manager](../../sys/README.md#manager). The manager passes only for a query that originates on this node: a query
over a link and a query from an MCP agent are refused for it. The operations refuse a query that is not local themselves. The user holds no claim of its own, since
the user is the identity the claim creates. A local caller that presents no identity is rewritten
to the node's identity.

## Fields

* Check ([`mod.auth.check`](../../auth/types/mod.auth.check.md)) – The embedded base check carrying the Nonce and ActorID.

In JSON the embedded check's fields appear directly in the `Object` value, not
under a `Check` key.

## Example

```json
{
  "Type": "mod.user.claim_node_action",
  "Object": {
    "Nonce": "a1b2c3d4e5f60718",
    "ActorID": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"
  }
}
```
