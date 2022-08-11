# public

All ressources to be hosted with the process should be stored in the public folder and its subdirectories. With express as web framework the public folder is served as [static files](https://expressjs.com/en/starter/static-files.html). The public directory itself must not be referenced in the URL path.

## [workspaces](https://github.com/GEOLYTIX/xyz/tree/v4/public/workspaces)

JSON workspace files do not contain sensitive data or keys and may be deployed as public resources. The dev.json workspace is provided as reference for documentation. The dev workspace is deployed as [geolytix.dev/latest](https://geolytix.dev/latest)

## [views](https://github.com/GEOLYTIX/xyz/tree/v4/public/views)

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

## [workspace/?key](https://github.com/GEOLYTIX/xyz/blob/v4/mod/workspace/_workspace.js)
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

### [cluster](https://github.com/GEOLYTIX/xyz/wiki/XYZ#cluster)

The cluster endpoint returns an array of cluster locations from a parameterised request. The **layer** key, **table** name, and geometry field name (**geom**) are required parameters. The **dbs** connection, the location id field (**qID**) and projection(**srid**) are inferred from the layer object as retrieved from the workspace.

The **kmeans** algorithm will be applied if a kmeans parameter is provided.

The **dbscan** algorithm will be applied if a dbscan parameter is provided.

The kmeans algorithm will be nested within the dbscan algorithm if both parameters are provided.

A grid algorithm will be applied if neither the kmeans or dbscan parameter are available. A **resolution** (default 0.1) parameter can be provided to define the grid resolution. The zoom level parameter **z** is required for the grid aggregation algorithm. The **hexgrid** flag can be set to use a hex grid within the grid algorithm.

Aggregation of **cat** field values is dependent on the **theme** type (`graduated` or `categorised`). The **aggregate** parameter can be overwritten to provide an array of cat values in the cluster response.

The **size** parameter can be used to calculate the cluster size from the sum of numeric field values instead of the cluster location count property.

The **label** property is a field name to be assigned as label property to a cluster location. The first value from an aggregated array will be assigned to cluster with multiple locations.

- layer(required): layer key
- table(required): datasource table
- geom(required): geometry field name in table
- kmeans: float
- dbscan: float
- resolution: float, defaults to 0.1
- z: required for grid aggregation
- hexgrid: boolean
- cat: field name for categories
- theme: `graduated` or `categorised`
- aggregate: PostgreSQL aggregation to be applied (eg. `sum`, `avg`, `array_agg`)
- size: field name to calculate size
- label: field name for label

### mvt

### geojson

### grid

## provider

### cloudfront

### cloudinary

### file

# [view/:template?](https://github.com/GEOLYTIX/xyz/blob/v4/mod/view.js)

The view endpoint requires a template key. If not provided, the default MAPP view will be returned. Parameter in double braces will be substituted if matched or removed before the HTML response is sent. The root endpoint will redirect to the view API to server the default MAPP view.