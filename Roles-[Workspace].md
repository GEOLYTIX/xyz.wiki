The Workspace of an XYZ instance can be composed from multiple templates.

A template is a JSON object defined in the `workspace.templates{}` object. Templates allow to use the same JSON object [eg. locale, layer] by referencing the template rather than duplicating an object. In example below the OSM layer is defined as a template and referenced in two locales ["free", "uk"].

Roles allow to restrict access to a JSON object. The "uk" locale can only be accessed by a user with the "uk" role.

```json
{
  "templates": {
    "OSM": {
      "display": true,
      "format": "tiles",
      "URI": "https://{a-c}.tile.openstreetmap.org/{z}/{x}/{y}.png"
    }
  },
  "locales": {
    "free": {
      "layers": {
        "OSM": {
          "template": "OSM"
        }
      }
    },
    "uk": {
      "role": "uk",
      "layers": {
        "OSM": {
          "template": "OSM"
        }
      }
    }
  }
}
```

User roles are stored as strings in the `user.roles[]` array property of the user object from a user cookie. A query request which references a template must have a user cookie with a roles array that allows access to the template.

Roles will be nested if a workspace object is composed by merging a template with a role into another template with a role. The chain of roles recorded during composition is the **templateScope**. The "europe" locale in the next example can only be accessed by a user with the role "europe". The "germany" template can only be accessed by a user with the "germany" role. However, the "germany" locale is only referenced as nested locale in the "europe" locale. A request to the "germany" locale in the context of the "europe" locale will require the user to have the nested role "europe.germany".

A user with the nested role "europe.france.paris" may request a nested locale in which the "europe" template is fetched first, the "france" locale is then merged into the "europe" locale, and finally the "paris" locale is merged into the "europe.france" locale object. The XYZ workspace module which composes workspace objects from templates will return an error for the composition and the request is answered with a [401 [unauthorized]](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) response if the requesting user does not have access to the templateScope.

```json
{
  "templates": {
    "paris": {
      "role": "paris",
    },
    "france": {
      "role": "france",
      "locales": [
        "paris"
      ]
    },
    "germany": {
      "role": "germany"
    }
  },
  "locales": {
    "europe": {
      "role": "europe",
      "name": "Europe",
      "locales": [
        "france",
        "germany"
      ]
    }
  }
}
```

## Scope check

The `checkScope` method exported from the `mod/workspace/scopes.js` module grants access to a templateScope if any of the following is true.

* The templateScope array is empty. The object has no access restriction.
* The roles array contains the joined templateScope string, eg. `europe.germany`.
* The roles array contains a role which begins with the joined templateScope string followed by a dot. A user with the "europe.france.paris" role therefore also has access to the "europe" and "europe.france" objects.
* The joined templateScope string is `*`.
* Admin endpoints which set the roles param to `true` bypass the check.

> [!IMPORTANT]
> A user holding the individual "europe" and "germany" roles does **not** have access to the "europe.germany" templateScope as of v5. The legacy check in which the roles array must contain every scope of the templateScope chain is only applied if the [LEGACY_ROLES](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#legacy_roles) process environment flag is set. The flag is a temporary provision for forks migrating to the v5 scopes.

## Scopes endpoint

The set of templateScopes defined in a workspace is recorded in the `workspace.scopes{}` set as objects are composed. The `getScopes` method rebuilds the cache and composes every locale, nested locale, and layer with the role checks bypassed in order to record the complete set.

The scopes can be requested from the **/api/workspace/scopes** endpoint as a sorted array, or as a nested tree with the `tree=true` param. Admin credentials are required for the request.

**The /api/workspace/roles endpoint is deprecated** [since v4.24] and returns the same response as the scopes endpoint. The change is applied in the default admin view but must be applied in any custom admin view.

The `checkScope`, `getScopes`, `scopesArray`, and `scopesTree` methods are exported from the scopes module so that a host which resolves roles outside the Workspace API can evaluate scope strings with the same semantics. Access decisions can also be delegated to an external policy store with an [authorization provider](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Authorization).