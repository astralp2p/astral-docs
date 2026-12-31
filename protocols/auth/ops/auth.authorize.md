# auth.authorize

Ask this node whether an identity may take an action. An app asks it before it acts for a caller, about an action of its own or of the node. The node runs the walk it runs for its own operations ([auth, Authority](../README.md#authority)): vetoes, authorizers, contracts and external authorities.

The question is one action object on the channel. The identity it is about is the `ActorID` of the action, not the caller of the operation. The answer grants and saves nothing.

The identity asked about made no query to this node. A row that passes only a local query does not pass it.

A query whose origin is `network`, `mcp` or any origin other than local is answered `origin not allowed: <origin>` before the question is read.

An authorizer that is asked about an action answers from its own rules, and does not call this operation about the same action: the node would ask it again.

## Authorization

Asks [`mod.auth.ask_authorization_action`](../types/mod.auth.ask_authorization_action.md)`{}` for the caller, before it reads the question. If no row passes, it returns `error_message` `not permitted`. A session without a token asks as the node. The apphost [gate](../../apphost/README.md#gate) answers it `denied` unless `gate.tokenless` lists this operation.

| Module | Who passes? |
|--------|-------------|
| user | `actor == LocalUser` |
| auth | `actor == Node` |
| apphost | `actor` holds [`HostedIdentityRole`](../../apphost/types/mod.apphost.hosted_identity_role.md) |

## Arguments

* in (string8) – Input format.
* out (string8) – Output format.
* (stream) – One action: an object compiled into the node, or one of a type an app registered ([auth, Actions of an app](../README.md#actions-of-an-app)).

## Returned objects

The operation returns one of:
* An `ack` object if the identity may take the action.
* An `error_message` object reading `not permitted` if it may not. A caller that may not ask receives the same text.
* An `error_message` object reading `origin not allowed: <origin>` if the query is not local.
* An `error_message` object reading `<type> is a role` if the object is a role.
* An `error_message` object reading `<type> is not an action` if the object is neither, a bare `mod.auth.check` among them.
* An `error_message` object if the object cannot be read, one of a type the node does not know among them.

## Examples

```shellsession
$ echo '{"Type":"wiki.edit_page_action","Object":{"Check":{"Nonce":"a1b2c3d4e5f60718","ActorID":"0282fee8775757cdd8fda8b220195f5b8611312cd145c5a1a3aa55df210e779b2c"},"Page":"home"}}' \
    | astral-query auth.authorize -in json -out json
{"Type":"ack","Object":null}
```
