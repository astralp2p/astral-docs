# mod.sys.astrald_version

The astrald build a node runs.
An attachment of the [`sys`](../README.md#device) offering. [`sys.device`](../ops/sys.device.md) returns it too.

## Fields

* Version (string8) – The version the build was stamped with. A build of the
  repository is stamped with `git describe --tags --always --dirty`, and an app
  that embeds astrald with the Go module version it embeds. A build without a
  stamp reads the first 8 characters of its revision, followed by `-dirty` for a
  modified tree, else its module version, else `unknown`.

## Example

```json
{
  "Type": "mod.sys.astrald_version",
  "Object": {
    "Version": "v0-alpha1-1749-g18bdb38e"
  }
}
```
