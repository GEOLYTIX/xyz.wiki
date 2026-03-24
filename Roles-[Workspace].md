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

Roles will be nested if a workspace object is composed by merging a template with a role into another template with a role. The "europe" locale in the next example can only be accessed by a user with the role "europe". The "germany" template can only be accessed by a user with the "germany" role. However, the "germany" locale is only referenced as nested locale in the "europe" locale. A request to the "germany" locale in the context of the "europe" locale will require the user to have either the "europe" and "germany" roles or the nested role "europe.germany".

A user with the nested role "europe.france.paris" may request a nested locale in which the "europe" template is fetched first, the "france" locale is then merged into the "europe" locale, and finally the "paris" locale is merged into the "europe.france" locale object. The XYZ workspace module which composes workspace objects from templates will abort the request with a [400[unauthorized]](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) error response if the requesting user does not have the "europe.france.paris" role.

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