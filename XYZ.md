XYZ is the host / backend.

# routing

HTTP trigger must be routed to the XYZ API script.

# [api](https://github.com/GEOLYTIX/xyz/blob/snowpack/api/api.js)

The API script requires all endpoint modules. All routed [http.ClientRequest](https://nodejs.org/api/http.html#class-httpclientrequest) (and [http.ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse)) must pass as arguments through the async method exported from the API module.

Requests for login, logout, and user registration are short circuited.

All other requests _await_ for the auth module to decode a user object from a token provided with the request.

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

## auth

## cookie

## delete

## key

## list

## log

## login

## register

## saml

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