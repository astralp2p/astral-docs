# mod.sys.register_manager_request

The registration an app sends to
[`sys.register_manager`](../ops/sys.register_manager.md) to become the
node's manager.

## Fields

* Name (string8) – The name the app gives itself. The node does not verify it.
* ContractPermits ([]mod.auth.permit) – The permits the app asks to hold in a
  signed node→manager contract, each with its constraints. It may hold
  [`mod.auth.sudo_action`](../../auth/types/mod.auth.sudo_action.md).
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
      { "Action": "mod.user.see_swarm_action" }
    ],
    "Policies": []
  }
}
```
