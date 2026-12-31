# mod.sys.register_manager_request

The registration an app sends to
[`sys.register_manager`](../ops/sys.register_manager.md) to become the
node's manager.

## Fields

* Name (string8) – The name the app gives itself. The node does not verify it.
* ContractPermits ([]mod.auth.clause) – The clauses the app asks to hold in a
  signed node→manager contract, each with its constraints. A clause names an
  action ([auth, Kinds of type](../../auth/README.md#kinds-of-type)); a role is
  refused. The node issues the contract. A clause grants what a
  [chain root](../../auth/README.md#chain-roots) of the node answers: its own VFSes, and, on a
  claimed node, object reads, object searches and `mod.vfs.read_action` on any VFS.
  A clause also grants what an active contract to the node carries with a `Delegation` of 1 or more.
  Send the list empty. The field keeps its name `ContractPermits`.
* Policies ([]mod.sys.policy_binding) – Removed. The field stays on the wire, and the node ignores it: it neither
  reads nor refuses a [`mod.sys.policy_binding`](mod.sys.policy_binding.md).
  Send an empty list.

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
