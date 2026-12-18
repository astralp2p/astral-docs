# mod.sys.policy_binding

The wire form of one entry of
[`mod.sys.register_manager_request`](mod.sys.register_manager_request.md)
`Policies`. The field stays on the wire, but the node ignores it: policies are
removed, and [`sys.register_manager`](../ops/sys.register_manager.md) neither
reads nor refuses a binding. A manager sends none.

## Fields

* Policy (string8) – The name of the policy.
* Operation (string8) – The name of the operation that decides it.
* Timeout (duration) – How long a decision may take.

## Example

```json
{
  "Type": "mod.sys.policy_binding",
  "Object": {
    "Policy": "swarm_join",
    "Operation": "cp.decide_join",
    "Timeout": 60000000000
  }
}
```
