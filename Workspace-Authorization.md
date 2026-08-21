Workspace composition can delegate its access decisions to a per user authorization provider as of v5. This allows a host to authorize against an external policy store such as [OpenFGA](https://openfga.dev), OPA, or Cerbos without reimplementing the Workspace API in a shim.

Access decisions previously ran through a synchronous `checkScope` against the roles array in the user token with no seam for substitution. The `mod/workspace/authorization.js` module is that seam.

The [Roles [Workspace]](https://github.com/GEOLYTIX/xyz/wiki/Roles-%5BWorkspace%5D) wiki page documents the default scope semantics which continue to apply for a user without a provider.

## Registering a provider

The module holds a keyed registry. A provider is an object with an asynchronous `checkScope` method.

```js
import { setAuthorizationProvider } from '@geolytix/xyz-app/mod/workspace/authorization.js';

setAuthorizationProvider('openfga', {
  async checkScope(context) {
    // context.scope, context.scopeKey, context.obj, context.user
    return await policyStore.allowed(context.user.email, context.scopeKey);
  },
});
```

Calling the method without a provider argument clears the registration for the key.

## The AuthorizationContext

The `authorizeScope(context)` method is awaited by both `composeObj` and `mergeTemplateIntoObj`, so content of a denied template never reaches the composed object.

| Property | Description |
| --- | --- |
| `scope` | The templateScope chain of the object being composed. |
| `scopeKey` | The joined scope chain. The key matches the identifiers recorded in `workspace.scopes`. |
| `obj` | The object being composed. |
| `user` | The requesting user. |

## Provider selection

The provider is selected **per user** through the `user.authorization_provider` property rather than a global flag, so several providers can coexist in one instance.

* Without the property the decision is the synchronous `checkScope` against the `user.roles` array. Behaviour is therefore unchanged for every user which has no provider.
* A missing provider for the key, a return value which is not `true`, or a thrown error all deny. The seam fails closed.
* A user with a provider bypasses the `roles{}` accessRoles gate of an object so the provider alone decides.

The property is assigned by the composing host and is **not stored in the ACL**. It is therefore carried across a cookie refresh and into the signed `api_user` of an API key.

## Breaking changes for hosts

* `composeObj` takes a **user object** as its second argument rather than a roles array. The whole user object is threaded through composition.
* `AuthorizationContext.roles` became `AuthorizationContext.user`.

## Reusable scope methods

A host which resolves roles outside the Workspace API can evaluate scope strings with the canonical semantics. The `mod/workspace/scopes.js` module exports `checkScope`, `getScopes`, `scopesArray`, and `scopesTree`. The `scopesArray` and `scopesTree` methods are pure transforms rather than request handlers, and the responses of the `/api/workspace/scopes` endpoint are unchanged.
