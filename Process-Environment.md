The XYZ Node [process](https://nodejs.org/api/process.html).[env](https://nodejs.org/api/process.html#processenv) can be configured with variables. Environment variables must be string type only.

**The process.env contains sensitive information and must be kept secret at all times.**

Below is an example for [geolytix.dev/latest](https://geolytix.dev/latest).

```
"env": {
 "TITLE": "XYZ v4.beta",
 "DIR": "/latest",
 "WORKSPACE": "file:public/workspaces/dev.json",
 "SRC_DIR": "/latest",
 "SRC_CDN": "dev.geolytix.io",
 "PUBLIC": "postgres://[user]:[password]@[host]:[port]/[database]|[schema]",
 "USER_DOMAINS": "geolytix,gmail",
 "PASSWORD_REGEXP": "(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])^.{12,}$",
 "SECRET": "Reason tatters, the forces tear loose from the axis",
 "TRANSPORT_HOST": "smtp-relay.gmail.com",
 "TRANSPORT_EMAIL": "address@mail.domain",
 "TRANSPORT_PASSWORD": "[password]",
 "DBS_MAPP": "postgres://[user]:[password]@[host]:[port]/[database]",
 "DBS_DEV": "postgres://[user]:[password]@[host]:[port]/[database]",
 "DBS_WEBSITE": "postgres://[user]:[password]@[host]:[port]/[database]",
 "KEY_MAPBOX": "[key]",
 "KEY_CLOUDFRONT": "[key]",
 "KEY_GOOGLE": "key=[key]",
 "KEY_HERE": "apiKey=[key]",
 "KEY_LOGFLARE": "[key]",
 "LOGS": "workspace,templates"
}
```

### TITLE

The TITLE variable is passed by the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#view) as title param to the view template. The TITLE is also used by the [Cookie API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#cookie) as name for cookies set as response header. TITLE defaults to 'GEOLYTIX | XYZ'.

### DIR

DIR is the path which extends the domain for all requests. Run locally with a DIR value '/latest' the XYZ API would be accessible on **localhost:3000/latest/api/***. The DIR default is an empty string.

### PORT

The PORT can be set for instances which use express. The default PORT is 3000.

### WORKSPACE

A resource locator for the [Workspace API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#workspace-1).

```
WORKSPACE: "https://geolytix.github.io/xyz/public/workspaces/dev.json"
```

Any http(s) url which resolves to a JSON document without the need for authentication is valid.

```
WORKSPACE: "file:../xyz_resources/myWorkspace.json"
```

The `file:` prefix allos the Workspace API to the [File API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#file).

```
WORKSPACE: "cloudfront:dev.geolytix.io/mapp/workspace.json"
```

The `cloudfront:` prefix will request the workspace document through the [Cloudfront provider module](https://github.com/GEOLYTIX/xyz/wiki/XYZ#cloudfront).

```
"WORKSPACE": "mongodb:{\"db\":\"workspace\",\"collection\":\"dev\",\"query\":{\"locales\":{\"$exists\":true}}}"
```

The `mongodb:` prefix will request the workspace document from the [mongodb provider](https://github.com/GEOLYTIX/xyz/wiki/XYZ#mongodb).

```
WORKSPACE_AGE: 60000
```

The time in milliseconds before the workspace cache will be retired from the [Workspace API cache](https://github.com/GEOLYTIX/xyz/wiki/XYZ#cache).

### SRC_*

SRC_* wildcards are matched to request parameter or SRC_* parameter in the workspace for substitution.

SRC_DIR: "/latest" will replace any occurance of ${DIR} in the workspace.

```js
"plugins": [
 // Parameter and brackets will substituted with '/latest'
 "${DIR}/js/plugins/cluster_panel.js"
]
```

### PUBLIC | PRIVATE

Directive for the XYZ instance [authentication strategy](https://github.com/GEOLYTIX/xyz/wiki/Security#authentication-strategy). The PUBLIC or PRIVATE value is a DBS connection string for the [Access Control List (ACL)](https://github.com/GEOLYTIX/xyz/wiki/Security#acl).

### USER_DOMAINS

Comma seperated list of valid email domains for user registration.

### PASSWORD_REGEXP

Overwrites the default Regular Expression used to validate password complexity in the user/register endpoint. Defaults to `(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])^.{10,}$` if not specified.

### TRANSPORT

### DBS_*

### KEY_*

### LOGS

A comma seperated string of terms for the [logger](https://github.com/GEOLYTIX/xyz/wiki/XYZ#logger) utility.