# mod.user.expulsion

The unsigned body of a swarm ban: Issuer permanently bans Subject from the swarm. Wrap it in [`mod.user.signed_expulsion`](mod.user.signed_expulsion.md) before storing, propagating, or verifying.

Only the user key issues an expulsion. SwarmState admits an expulsion whose Issuer is the swarm's user and refuses the user's own. [`user.expel`](../ops/user.expel.md) issues it with no request. An expulsion that names an expel request ([`mod.user.expel_request`](mod.user.expel_request.md)) in RequestID, with that request's Subject as its own, fulfils the request ([`mod.user.request_status`](mod.user.request_status.md)).

## Fields

* Issuer (identity) – Identity of the user issuing the ban.
* Subject (identity) – Identity of the node or user being banned.
* ExpelledAt (time) – Timestamp at which the ban was issued.
* RequestID (object_id, optional) – Entry ID of the stored
  [`mod.user.signed_expel_request`](mod.user.signed_expel_request.md) the
  expulsion answers. It is not the ID of the unsigned request body. `null` when
  the user expels with no request.

RequestID comes last, so the earlier fields keep their offsets. An expulsion
encoded without the field does not decode.

The signable text is one ASCII line:

```
<issuer> expels <subject> from the swarm
```

The text leaves RequestID out, so the text a user reads on a text-only signer
does not change. A text signature still covers it: the signer signs the text
after a commitment, the first 15 bytes of the expulsion's object ID hash, which
RequestID changes.

## Example

```json
{
  "Type": "mod.user.expulsion",
  "Object": {
    "Issuer": "0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c",
    "Subject": "03a7c1f5b9d4e62a8f730ce15d2b4a9c11e8d77c3b5f04a6d92e1b8f72c4d3e5a6",
    "ExpelledAt": "2026-12-09T10:00:00Z",
    "RequestID": null
  }
}
```
