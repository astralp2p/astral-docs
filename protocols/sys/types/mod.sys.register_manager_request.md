# mod.sys.register_manager_request

The registration an app sends to
[`sys.register_manager`](../ops/sys.register_manager.md) to become the
node's manager.

## Fields

* Name (string8) – The name the app gives itself. The node does not verify it.
* ContractPermits ([]mod.auth.clause) – The clauses the app asks to hold in a
  signed node→manager contract, each with its constraints. A clause names an
  action ([auth, Kinds of type](../../auth/README.md#kinds-of-type)); a role is
  refused. The node issues the contract and roots no clause
  ([auth, Chain roots](../../auth/README.md#chain-roots)), so a clause grants nothing. The field keeps its name `ContractPermits`.
* Policies ([]mod.sys.policy_binding) – Removed. The node refuses a request that
  names any [`mod.sys.policy_binding`](mod.sys.policy_binding.md), so send an
  empty list.

## Example

```json
{
  "Type": "mod.sys.register_manager_request",
  "Object": {
    "Name": "control-plane",
    "ContractPermits": [],
    "Policies": []
  }
}
```
