XYZ is the host / backend.

# routing

HTTP trigger must be routed to the XYZ API script.

# environment (process)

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

# [api](https://github.com/GEOLYTIX/xyz/blob/main/api/api.js)

The API script requires all endpoint modules. All routed [http.ClientRequest](https://nodejs.org/api/http.html#class-httpclientrequest) (and [http.ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse)) must pass as arguments through the async method exported from this module.

Requests for login, logout, user registration, and saml are short circuited.

Requests which match saml in the URL path are passed to the [user.saml](https://github.com/GEOLYTIX/xyz/wiki/XYZ#saml) module.

Requests with the login parameter will passed to the [user.login](https://github.com/GEOLYTIX/xyz/wiki/XYZ#login) module.

Requests with the register parameter will be passed to the [user.register](https://github.com/GEOLYTIX/xyz/wiki/XYZ#register) module.

The cookie will be set to null and the response will redirect to the same location if a request with the logout parameter is received.

All other requests _await_ for the [auth](https://github.com/GEOLYTIX/xyz/wiki/XYZ#auth) module to decode a user object from a token provided with the request.

Requests for the [User](https://github.com/GEOLYTIX/xyz/wiki/XYZ#user), [Proxy](https://github.com/GEOLYTIX/xyz/wiki/XYZ#proxy), and [Provider](https://github.com/GEOLYTIX/xyz/wiki/XYZ#provider) APIs do not require the workspace and will be short circuited to the associated modules.

All other modules require access to the workspace. The [workspace.cache](https://github.com/GEOLYTIX/xyz/wiki/XYZ#cache) module makes the workspace available on subsequent calls to the same [serverless] function.

A request which does not match any XYZ API is passed with the default view template to the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#view).

# [layer](https://github.com/GEOLYTIX/xyz/blob/main/mod/layer/_layer.js)

Layer API modules will validate request parameter. No SQL may be sent as request parameter. Filter provided as a stringified JSON which will be transformed by the [sqlFilter](https://github.com/GEOLYTIX/xyz/wiki/XYZ#sqlfilter) module for requests to the data source. Roles assigned to the request params user object will be evaluated by the [roles](https://github.com/GEOLYTIX/xyz/wiki/XYZ#roles) module.

## [cluster](https://github.com/GEOLYTIX/xyz/blob/main/mod/layer/cluster.js)

The layer.cluster module serves the cluster endpoint. The module will check for roles and filter params before building a query string to be sent to the layers database connection.

## [geojson](https://github.com/GEOLYTIX/xyz/blob/main/mod/layer/geojson.js)

The Geojson API returns an array of geojson features.

`layer.qID` field will be assigned as the feature id.

`layer.geom` field will be assigned as the feature geometry.

`layer.properties` will assign feature properties.

## [grid](https://github.com/GEOLYTIX/xyz/blob/main/mod/layer/grid.js)

## [mvt](https://github.com/GEOLYTIX/xyz/blob/main/mod/layer/mvt.js)

# [location](https://github.com/GEOLYTIX/xyz/blob/main/mod/location/_location.js)

## [delete](https://github.com/GEOLYTIX/xyz/blob/main/mod/location/delete.js)

## [get](https://github.com/GEOLYTIX/xyz/blob/main/mod/location/get.js)

## [new](https://github.com/GEOLYTIX/xyz/blob/main/mod/location/new.js)

The Location API /new endpoint requires string parameter for the locale, layer, and table. The location's geometry must be provided as stringified JSON in POST request body.

The new method will insert the new location into the specified layer table and returns an ID generated from a table constraint on the ID field specified in the layer configuration.

## [update](https://github.com/GEOLYTIX/xyz/blob/main/mod/location/update.js)

The update method will run an update query on location defined by it's locale, layer, table, and id parameter.

The fields and their updated values must be provided as stringified JSON in the request's POST body.

# [provider](https://github.com/GEOLYTIX/xyz/blob/main/mod/provider/_provider.js)

Provider modules allow redirection of requests from other modules to external APIs or the process file system.

## [cloudfront](https://github.com/GEOLYTIX/xyz/blob/main/mod/provider/cloudfront.js)

The cloudfront module provides an interface to the [AWS-SDK](https://www.npmjs.com/package/aws-sdk). The cloudfront module can either return a [signedURL](https://aws.amazon.com/blogs/developer/generate-presigned-url-modular-aws-sdk-javascript/) if the `signedURL=true` URL parameter is set in a request to the API. Otherwise the module will the fetch a file from the signed URL and return the file content as text or JSON. A private key file must be provided in the process root directory to provide access to private cloudfront resources. The name of the key file, excluding the .pem extension must be provided as the process.env.KEY_CLOUDFRONT environment variable.

## [cloudinary](https://github.com/GEOLYTIX/xyz/blob/main/mod/provider/cloudinary.js)

## [file](https://github.com/GEOLYTIX/xyz/blob/main/mod/provider/file.js)

The File API allows access to the process file system. The root for file locator strings is set to the process / repository root. It is possible to step into the parent directory by prefixing the locator path with `..`.

## [mongodb](https://github.com/GEOLYTIX/xyz/blob/main/mod/provider/mongodb.js)

The MongoDB provider expectst a params object to interface a Mongo database.collection. The db and collection parameter are required. The `MONGODB` environment variable must be defined as a connection string in order to establish a connection with the MongoDB.

```JS
params = {
  db: "workspace", // name of the mongo database. required
  collection: "dev", // name of the database collection. required
  query: {
    locales: {
      $exists:true
    }
  }, // the query object provided with the findOne method.
  options: {}, // the options object provided with the findOne method.
  lang: {}, // the language object provided with the findOne method.
}
```

# templates

## custom

## mails

## msgs

## views

# [user](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/_user.js)

## [acl](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/acl.js)

## [admin](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/admin.js)

## [auth](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/auth.js)

The user.auth method checks for a token provided either as URL parameter or in a cookie. The async module method will attempt to verify the token signature with using the [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) library. 

The session ID is checked against the user record in the access control list (ACL) if the process is configured to use sessions.

Administrative rights are stripped from token provided as URL parameter. A check against the API key stored with the user record in the ACL is undertaken if the decoded URL parameter token has an API flag.

A cookie with a signed token is set on the response header once an URL parameter token has been verified.

The user.auth method returns the user object once a token signature has been verified.

## [cookie](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/cookie.js)

## [delete](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/delete.js)

## [key](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/key.js)

## [list](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/list.js)

## [log](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/log.js)

## [login](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/login.js)

## [register](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/register.js)

## [saml](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/saml.js)

## [token](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/token.js)

## [update](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/update.js)

## [verify](https://github.com/GEOLYTIX/xyz/blob/main/mod/user/verify.js)

# [workspace](https://github.com/GEOLYTIX/xyz/blob/main/mod/workspace/_workspace.js)

## [assignDefaults](https://github.com/GEOLYTIX/xyz/blob/main/mod/workspace/assignDefaults.js)

## [assignTemplates](https://github.com/GEOLYTIX/xyz/blob/main/mod/workspace/assignTemplates.js)

## [cache](https://github.com/GEOLYTIX/xyz/blob/main/mod/workspace/cache.js)

The workspace will be cached by the Workspace API module. A timestamp is assigned to the workspace after the workspace object has been fetched from source, with defaults and templates being assigned. The workspace will be created if the time passed since the last caching exceeds the `WORKSPACE_AGE` environment variable in milliseconds. 

## [defaults](https://github.com/GEOLYTIX/xyz/blob/main/mod/workspace/defaults.js)

## [httpsAgent](https://github.com/GEOLYTIX/xyz/blob/main/mod/workspace/httpsAgent.js)

# [gazetteer](https://github.com/GEOLYTIX/xyz/blob/main/mod/gazetteer.js)

# [proxy](https://github.com/GEOLYTIX/xyz/blob/main/mod/proxy.js)

# [query](https://github.com/GEOLYTIX/xyz/blob/main/mod/query.js)

# [view](https://github.com/GEOLYTIX/xyz/blob/main/mod/view.js)

# utils

## [clone](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/clone.js)

## [dbs](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/dbs.js)

## [logger](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/logger.js)

The logger module receives a message `msg` and term `log` as arguments. The message will be logged if a set from the split [process.env.LOGS](https://github.com/GEOLYTIX/xyz/wiki/XYZ#logs) has the log term provided with the message. If not, the logger module will return.

Valid logger terms are `req`, `req_url`, `query`, `query_params`, `mvt`, `saml_response`, `mailer`, `templates`, and `workspace`.

The message can be written to the Logflare API if a valid source and API key are defined in the process.env.KEY_LOGFLARE variable. Otherwise the message will be passed as argument to console.log().

## [mailer](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/mailer.js)

## [merge](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/merge.js)

## [roles](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/roles.js)

## [sqlFilter](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/sqlFilter.js)

The sqlFilter module turns a JSON filter object into a SQL filter string to be passed into a SQL query. The ${filter} substitution parameter is reserved for this use case. The sqlFilter module is only triggered when the layer parameter is provided.

The filter object consists of one or more keys which represent the table field to be filtered. The keyed object has a type key which identifies the filter type. Supported filter types are:

* eq: equal
* match: exact match
* like: ilike
* gt: greater than
* gte: greater or equal to
* lt: lesser than
* lte: lesser or equal to
* boolean: true or false
* in: in array
* ni: not in array

The `or` type instead of field key will create an OR filter condition of the filter inside the `'or':[]` array.

```js
{
  "is_equal_to": {
    "eq": "foo"
  },
  "is_empty": {
  },
  "matches_and_gt": {
    "match": "bar",
    "gr": 12
  },
  "is_like": {
    "like": "foo, bar"
  },
  "greater_than": {
    "gt": 123
  },
  "lesser_than": {
    "lt": 123
  },
  "greater_or_equal_than": {
    "gte": 123.45
  },
  "lesser_or_equal_than": {
    "lte": 123.45
  },
  "or": [
    {
      "boolean_true": {
        "boolean": true
      }
    },
    {
      "boolean_false": {
        "boolean": false
      }
    }
  ],
  "not_in_array": {
    "ni": ["foo", "bar"]
  },
  "in_array": {
    "in": ["foo", "bar"]
  }
}
```

## [validateRequestParams](https://github.com/GEOLYTIX/xyz/blob/main/mod/utils/validateRequestParams.js)