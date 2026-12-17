# mod.sys.register_manager_request

The registration an app sends to
[`sys.register_manager`](../ops/sys.register_manager.md) to become the
node's manager.

## Fields

* Name (string8) – The name the app gives itself. The node does not verify it.
* ContractPermits ([]mod.auth.clause) – The clauses the app asks to hold in a
  signed node→manager contract, each with its constraints. A clause names a
  [grantable action](../../auth/README.md#kinds-of-type); a role or any other action is
  refused. The field keeps its name `ContractPermits`.
* Policies ([]mod.sys.policy_binding) – Removed. The node refuses a request that
  names any [`mod.sys.policy_binding`](mod.sys.policy_binding.md), so send an
  empty list.

## Example

```json
{
  "Type": "mod.sys.register_manager_request",
  "Object": {
    "Name": "control-plane",
    "ContractPermits": [
      { "Type": "mod.objects.read_object_action" }
    ],
    "Policies": []
  }
}
```
