XYZ is the host / backend.

# routing

HTTP trigger must be routed to the XYZ API script.

# [api](https://github.com/GEOLYTIX/xyz/blob/v4/api/api.js)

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

# [layer](https://github.com/GEOLYTIX/xyz/blob/v4/mod/layer/_layer.js)

## [cluster](https://github.com/GEOLYTIX/xyz/blob/v4/mod/layer/cluster.js)

The layer.cluster module serves the cluster endpoint. The module will check for roles and filter params before building a query string to be sent to the layers database connection.

## [geojson](https://github.com/GEOLYTIX/xyz/blob/v4/mod/layer/geojson.js)

## [grid](https://github.com/GEOLYTIX/xyz/blob/v4/mod/layer/grid.js)

## [mvt](https://github.com/GEOLYTIX/xyz/blob/v4/mod/layer/mvt.js)

# [location](https://github.com/GEOLYTIX/xyz/blob/v4/mod/location/_location.js)

## [delete](https://github.com/GEOLYTIX/xyz/blob/v4/mod/location/delete.js)

## [get](https://github.com/GEOLYTIX/xyz/blob/v4/mod/location/get.js)

## [new](https://github.com/GEOLYTIX/xyz/blob/v4/mod/location/new.js)

## [update](https://github.com/GEOLYTIX/xyz/blob/v4/mod/location/update.js)

# [provider](https://github.com/GEOLYTIX/xyz/blob/v4/mod/provider/_provider.js)

## cloudfront

## cloudinary

## file

# templates

## custom

## mails

## msgs

## views

# [user](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/_user.js)

## [acl](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/acl.js)

## [admin](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/admin.js)

## [auth](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/auth.js)

The user.auth method checks for a token provided either as URL parameter or in a cookie. The async module method will attempt to verify the token signature with using the [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) library. 

The session ID is checked against the user record in the access control list (ACL) if the process is configured to use sessions.

Administrative rights are stripped from token provided as URL parameter. A check against the API key stored with the user record in the ACL is undertaken if the decoded URL parameter token has an API flag.

A cookie with a signed token is set on the response header once an URL parameter token has been verified.

The user.auth method returns the user object once a token signature has been verified.

## [cookie](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/cookie.js)

## [delete](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/delete.js)

## [key](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/key.js)

## [list](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/list.js)

## [log](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/log.js)

## [login](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/login.js)

## [register](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/register.js)

## [saml](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/saml.js)

## [token](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/token.js)

## [update](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/update.js)

## [verify](https://github.com/GEOLYTIX/xyz/blob/v4/mod/user/verify.js)

# [workspace](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/_workspace.js)

## [assignDefaults](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/assignDefaults.js)

## [assignTemplates](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/assignTemplates.js)

## [cache](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/cache.js)

## [defaults](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/defaults.js)

## [httpsAgent](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/httpsAgent.js)

# [gazetteer](https://github.com/GEOLYTIX/xyz/blob/v4/mod/gazetteer.js)

# [proxy](https://github.com/GEOLYTIX/xyz/blob/v4/mod/proxy.js)

# [query](https://github.com/GEOLYTIX/xyz/blob/v4/mod/query.js)

# [view](https://github.com/GEOLYTIX/xyz/blob/v4/mod/view.js)

# utils

## [clone](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/clone.js)

## [dbs](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/dbs.js)

## [logger](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/logger.js)

## [mailer](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/mailer.js)

## [merge](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/merge.js)

## [roles](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/roles.js)

## [sqlFilter](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/sqlFilter.js)

## [validateRequestParams](https://github.com/GEOLYTIX/xyz/blob/v4/mod/utils/validateRequestParams.js)