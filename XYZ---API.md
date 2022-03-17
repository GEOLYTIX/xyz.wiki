# public

All ressources to be hosted with the process should be stored in the public folder and its subdirectories. With express as web framework the public folder is served as [static files](https://expressjs.com/en/starter/static-files.html). The public directory itself must not be referenced in the URL path.

## workspaces

## [views](https://github.com/GEOLYTIX/xyz/tree/snowpack/public/views)

The default view, user admin, login, and registration views, along with some custom views are stored in the public views folder and it's subdirectories.

## css

## js

## icons

# api

## query

## location

### new

### get

### update

### delete

## user

### admin

### register

### verify

### delete

### update

### list

### log

### key

### token

### cookie

## [workspace/?key](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/workspace/_workspace.js)
A key is required to get a response from the workspace endpoint.

### defaults
The default key returns the defaults assigned to workspace objects.

### layer
If accessible the requested layer JSON is returned. URL params must include the locale and layer key eg. `?locale=UK&layer=OSM`

### locale
If accessible the requested locale JSON is returned. URL params must inlcude the locale key eg. `?locale=UK`

An array of layer keys accessible through the locale are returned.

### locales
Returns an array (key, name) of accessible locales in the workspace.

### roles
An array of roles found in the locale is returned.

### templates
Returns an array of template keys from the workspace.

## layer

### cluster

### mvt

### geojson

### grid

## provider

### cloudfront

### cloudinary

### file

# [view/:template?](https://github.com/GEOLYTIX/xyz/blob/snowpack/mod/view.js)

The view endpoint requires a template key. If not provided, the default MAPP view will be returned. Parameter in double braces will be substituted if matched or removed before the HTML response is sent. The root endpoint will redirect to the view API to server the default MAPP view.