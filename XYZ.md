XYZ is the host / backend.

# routing

HTTP trigger must be routed to the XYZ API script.

# [api](https://github.com/GEOLYTIX/xyz/blob/snowpack/api/api.js)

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

# [layer](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/_layer.js)

## [cluster](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/cluster.js)

The layer.cluster module serves the cluster endpoint. The module will check for roles and filter params before building a query string to be sent to the layers database connection.

## [geojson](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/geojson.js)

## [grid](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/grid.js)

## [mvt](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/mvt.js)

# [location](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/location/_location.js)

## [delete](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/location/delete.js)

## [get](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/location/get.js)

## [new](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/location/new.js)

## [update](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/location/update.js)

# [provider](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/provider/_provider.js)

## cloudfront

## cloudinary

## file

# templates

## custom

## mails

## msgs

## views

# [user](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/_user.js)

## [acl](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/acl.js)

## [admin](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/admin.js)

## [auth](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/auth.js)

The user.auth method checks for a token provided either as URL parameter or in a cookie. The async module method will attempt to verify the token signature with using the [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) library. 

The session ID is checked against the user record in the access control list (ACL) if the process is configured to use sessions.

Administrative rights are stripped from token provided as URL parameter. A check against the API key stored with the user record in the ACL is undertaken if the decoded URL parameter token has an API flag.

A cookie with a signed token is set on the response header once an URL parameter token has been verified.

The user.auth method returns the user object once a token signature has been verified.

## [cookie](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/cookie.js)

## [delete](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/delete.js)

## [key](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/key.js)

## [list](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/list.js)

## [log](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/log.js)

## [login](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/login.js)

## [register](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/register.js)

## [saml](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/saml.js)

## [token](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/token.js)

## [update](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/update.js)

## [verify](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/verify.js)

# [workspace](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/_workspace.js)

## [assignDefaults](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/assignDefaults.js)

## [assignTemplates](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/assignTemplates.js)

## [cache](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/cache.js)

## [defaults](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/defaults.js)

## [httpsAgent](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/httpsAgent.js)

# [gazetteer](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/gazetteer.js)

# [proxy](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/proxy.js)

# [query](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/query.js)

# [view](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/view.js)

# utils

## [clone](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/clone.js)

## [dbs](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/dbs.js)

## [logger](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/logger.js)

## [mailer](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/mailer.js)

## [merge](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/merge.js)

## [roles](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/roles.js)

## [sqlFilter}(https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/sqlFilter.js)

## [validateRequestParams}(https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/utils/validateRequestParams.js)