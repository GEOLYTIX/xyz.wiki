XYZ is the host / backend.

# routing

HTTP trigger must be routed to the XYZ API script.

# [api](https://github.com/GEOLYTIX/xyz/blob/snowpack/api/api.js)

The API script requires all endpoint modules. All routed [http.ClientRequest](https://nodejs.org/api/http.html#class-httpclientrequest) (and [http.ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse)) must pass as arguments through the async method exported from this module.

Requests for login, logout, and user registration are short circuited.

Requests with the login parameter will passed to the user.login module.

Requests with the register parameter will be passed to the user.register module.

The cookie will be set to null and the response will redirect to the same location if a request with the logout parameter is received.

All other requests _await_ for the [auth](https://github.com/GEOLYTIX/xyz/wiki/XYZ#auth) module to decode a user object from a token provided with the request.



# [layer](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/_layer.js)

## [cluster](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/cluster.js)

The layer.cluster module serves the cluster endpoint. The module will check for roles and filter params before building a query string to be sent to the layers database connection.

## [geojson](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/geojson.js)

## [grid](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/grid.js)

## [mvt](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/layer/mvt.js)

# [location](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/location/_location.js)

## delete

## get

## new

## update

# [provider](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/provider/_provider.js)

## cloudfront

## cloudinary

## file

# [templates](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/templates/_templates.js)

## custom

## mails

## msgs

## views

# [user](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/_user.js)

## acl

## admin

## [auth](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/auth.js)

The user.auth method checks for a token provided either as URL parameter or in a cookie. The async module method will attempt to verify the token signature with using the [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) library. 

The session ID is checked against the user record in the access control list (ACL) if the process is configured to use sessions.

Administrative rights are stripped from token provided as URL parameter. A check against the API key stored with the user record in the ACL is undertaken if the decoded URL parameter token has an API flag.

A cookie with a signed token is set on the response header once an URL parameter token has been verified.

The user.auth method returns the user object once a token signature has been verified.

## cookie

## delete

## key

## list

## log

## [login](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/login.js)

## [register](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/register.js)

## [saml](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/user/saml.js)

## token

## update

## verify

# [workspace](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/_workspace.js)

## assignDefaults

## assignTemplates

## cache

## defaults

## httpsAgent

# dbs

# gazetteer

# proxy

# query

# view

# utils

## clone

## logger

## mailer

## merge

## roles

## sql_filter

## validateRequestParams