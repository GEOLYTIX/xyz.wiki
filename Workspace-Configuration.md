The workspace is a JSON document which defines locales, layers, and locations available to the MAPP library through the XYZ host.

This page provides an overview of the different configuration blocks contained within the workspace.

# .dbs
A default `workspace.dbs` is the fallback database connection for any query which does not have an implicit `dbs` parameter. The dbs key-value must have a corresponding [DBS_* environment variable](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#dbs_).

# .templates{}
The JSON `workspace.templates{}` holds template objects which can be referenced by their unique key.

## Template
A template can be a view, layer, or query [module].

Templates are only available to the XYZ API and are used to assemble a JSON locale and layers for the MAPP client.

### .template
The `.template` key-value is a string representation of a SQL [query] or html [view] template. If not implicit in the template definition a template string can be loaded from an external source.

### .src
The workspace is assembled and cached upon initialisation of an XYZ process. The template `src` is a reference for XYZ API to load the template from an external source. The source formats are supported:
* `https:` The template is loaded from a public URL.
* `file:` The template is loaded from the local file system. The root being the application root, only files from the `/public/*` directory can be loaded as templates when deployed. On the localhost it is possible to prefix the file path with a double dot to step out of the XYZ repository and load templates from other folders like so: `file:../resources_repository/templates/etc`
* `cloudflront:` The template will be loaded from the Cloudfront CDN. A [KEY_CLOUDFRONT environment variable](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#key_cloudfront) is required to provide signed access to secured Cloudfront ressources.

#### SRC_*
The Workspace API which assembles and caches the workspace will interpolate src strings prior to loading templates. A variable defined within a interpolation expression (`${variable}`) will be substituted with the corresponding [SRC_* environment variable](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#src_).

## Query [template]
A query template is referenced in parameterised request to prevent SQL injection. The XYZ API will never directly accept SQL as a paramater. A SQL query template must be referenced in a query request with parameters for the query template string interpolation being validated by the XYZ API or substituted in the database.

```js
"table_parameter_query": {
 "template": "SELECT * from ${table}",
},
"nnearest_locations": {
  "src": "file:/public/js/queries/nnearest_locations.sql",
  "dbs": "DEV"
},
"module_query": {
  "src": "file:/public/js/queries/infotip.js",
  "module": true,
  "dbs": "DEV"
},
```

### .module
A template flagged as a module (`.module = true`) must be loaded from an external source. The Workspace API will compile a JS module directly from the [file] source.

### .render()
A template render method cannot be assigned as a string value in the JSON workspace. The Workspace API will the `Module.exports` as the template .render() method when compiling a module from its source.

## View [template]
Application views are html templates available to the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#viewtemplate)

e.g. https://geolytix.dev/latest/view/embedded

```js
"embedded": {
 "src": "file:public/views/embedded.html"
}
```

## Layer [template]
Layer templates allow for the same layer to be used in multiple locales without the need to duplicate the layer JSON. The XYZ host will assign the layer JSON template to the layer JSON if referenced as layer.template key-value. Partials can be defined in the layer.templates[] array. Partials will be merged with the layer JSON instead of using Object.assign().

# .locale{}
The `workspace.locale{}` is the master template for all locales in a workspace.

# .locales{}
Each object referenced by its key in the `workspace.locales{}` object represents a locale available to the XYZ API. An array of available locales dependending on user role restrictions can be requested from the Workspace API. It is recommended to use simple [locale] keys for ease of programmatic use.

Available locales are listed for access in a dropdown in the default MAPP view. Without specifying a `locale` URL parameter.

# Locale
A locale defines the functional and geographical extent of a mapview. A locale JSON object can be retrieved from the Workspace API and must be passed to the _MAPP.Mapview_ decorator with the params argument. The default script will check whether any of the locale keys match MAPP.plugins and provide the mapview as well as the key argument to the plugin method.

## .name

A locale is referenced by it's `key`. A `name` can be defined for display in the locales dropdown. The locale key is assigned as name if undefined. 

## .extent{}

The locale `extent` defines the geopgraphic limits of the mapview. It is not possible to pan the viewport outside the defined extent. The extent will also limit the min zoom. It is not possible to zoom out to a level where the viewport would exceeed the extent. The mapview beyond the extent will covered with a shade if the `mask` flag is set in the extent configuration.

``` json
"extent": {
  "north": 91,
  "east": 91,
  "south": 91,
  "west": 91,
  "mask": true
}
```

## .view{}

The centre of the mapview view[port] will be set to the fit the locale extent. The `view` can be set to an implicit `lat`, `lng`, and `z`.

```json 
"view": {
  "lat": 91,
  "lng": 91,
  "z": 15
}
```

## .minZoom
The `.minZoom` integer value will limit the mapview's minimum zoom level. The relevant mapview zoom control will be disabled if the MinZoom level is matched by the current viewport.

## .maxZoom
The `.maxZoom` integer value will limit the mapview's maximum zoom level. The relevant mapview zoom control will be disabled if the MinZoom level is matched by the current viewport.

## .gazetteer{}
A gazetteer can be configured for a locale to provide a query tool for locations referenced by a location property matching a search term. The mapp.ui library provides an input interface to display the gazetteer query response in a dropdown for selection.

### .layer
A `layer` must be referenced by its `mapview.layers` key in order to query and get a location from the layer. Any current [layer] filter as well as role restrictions will apply.

### .qterm
The `qterm` defines the field which will be queried for the search term.

```json
"gazetteer": {
  "layer": "retailpoints",
  "qterm": "store_name"
}
```
Optional configuration keys are:

### .table
Query this `table` instead of the layer table.

### .placeholder
Set the gazetteer input placeholder. Can not be set within `.datasets[]`.

### .label
The field which will be returned in the results. By default this is the `qterm`, however it is possible to query one field but display a different field as label in the gazetteer results.

### .title
The title is shown next to the records in the gazetteer results. The title tag will default to `layer.name`, or `provider` is not implicit.

### .leading_wildcard
Whether the SQL search term should be prefixed with a wildcard [%].

### .limit
Limits the maximum number of results per search/dataset. Defaults to 10.

### .maxZoom
Limits the zoom level when setting the mapview viewport for a location from a gazetteer search. 

### .provider [plugin]
It is possible to enable external gazetteer services through plugins. These services may require API keys and are documented in their respective plugin documentation.

Plugins for access to [Google [Places]](https://github.com/GEOLYTIX/mapp/blob/main/plugins/googleMaps.md) and [Mapbox [Forward-Geocoding]](https://github.com/GEOLYTIX/mapp/blob/main/plugins/gazetteer_mapbox.md) are available in the MAPP repository.

A new location is being created from the external gazetteer response. The `gazetteer.layer` and `qterm` will be ignored for provider queries.

### .datasets[]
Additional queries are made for each dataset defined in the datasets array. A `placeholder` or `provider` can not be defined in a dataset. The `layer` and `limit` parameter will be taken from the gazetteer configuration if not implicit in the dataset configuration.

```json
"gazetteer": {
  "layer": "retailpoints",
  "qterm": "store_name",
  "leading_wildcard": true,
  "limit": 5,
  "datasets": [{
    "title": "Postcode"
    "qterm": "postcode"
  }]
}
```

## .roles{}
The `locale.roles{}` defines which user roles have access to a locale. A role is referenced by its key in the roles{} object. A role key prefixed with an exlamation mark indicates a negated role. The role expression applies to all users which do not have the negated role.

## .queryparams{}
The `locale.queryparams{}` will be assigned to the `layer.queryparams{}` and location `entry.queryparams{}`.

## .locator
The `.locator:true` flag can be set to add a locator button to the MAPP default view button column.

## .plugins[]
Plugins are javascript modules which are loaded and executed from src strings in the `locale.plugins[]` array.

```json
"plugins": ["path/script.js"]
```

## .[custom]{} mapview plugin
The MAPP default view script checks any locale keys against the `mapp.plugins{}` after a locale is used to initialise the mapview, but *before* layers are added to the mapview. The [custom] locale key-value is provided as first argument to the plugin method, and the mapview itself is provided as second argument.

## .svg_templates{}
SVG templates defined in the `locale.svg_templates{}` are cached as string values available for parameter substitution through the svgSymbols utility.

``` json
"svg_templates": {
  "template_pin": "https://geolytix.github.io/MapIcons/pins/pink_master_pin.svg"
}
```

## .layers{}

Only layers within the `locale.layers{}` object are available within the context of a locale being used to initialise a mapview.

A layer is referenced by its key in locale.layers{}. A JSON locale requested from the Workspace API will contain an array of layer [keys] available to the user requesting the locale for a mapview.

A [layer] template whose key is matching a key in the `.layers{}` object will be assigned to the layer object when the JSON layer is requested from the Workspace API.

# Layer
A JSON layer is a configuration object which can be added to a mapview. The MAPP library will decorate the JSON layer when it is added to the mapview to create a functional layer object which can be accessed through the mapview.layers list object.

## .template
When requested from the Workspace API a matching `layer.template` from the workspace templates will be assigned to the JSON layer.

## .templates[]
Multiple templates can be assigned to the JSON layer. The Workspace API will merge any templates from the workspace templates referenced in the `layer.templates[]` array.

## .name
If not set the JSON layer key will be assigned as the layer's name. The name is assigned to the header of a layer view.

## .meta
The meta property value will be parsed as innerHTML for an element in the `layer.view` node.

## .group
Layer views will be grouped in a layer listview group drawer. The key-value of the `layer.group` property will be assigned as the group element header.

## .groupmeta
The `layer.groupmeta` property value will be parsed as innerHTML for an element in the `layer.group` node which contains the `layer.view` node.

## .display
The `layer.display` will determine whether the layer is displayed as default when added to a mapview without a layers URL parameter overriding which set of layers should be displayed.

## .hidden
The `layer.hidden` flag controls whether a layer view is created and shown in the layers listview. A layer without a view element is still accessible programatically through the `mapview.layers{}` object.

## .toggleLocationViewEdits
By default all location [infoj] entries with an edit key are editable. Setting the `layer.toggleLocationViewEdits` will prefix all edit entries with an underscore character. A spanner icon will be added to the `location.view` header to toggle the edit entries.

## .roles{}
Role objects within the `layer.roles{}` define which user roles have access to a layer. Any role object referenced by its key in the `mapp.user.roles[]` array will be merged with the JSON layer when the layer is decorated by the MAPP library. Likewise any negated role object will be merged if the user does not have the referenced role.

A `.filter{}` object can be defined within a role. This filter will always be applied by any query which references the layer.

```json
"roles": {
  "foo": null,
  "!point": {
    "draw": {
      "polygon": true
    }
  },
  "draw_role": {
    "draw": {
      "point": true
    }
  },
  "fascia_filter": {
    "filter": {
      "fascia": {
        "in": ["Budgens", "Waitrose"]
      }
    }
  }
}
```

## .filter{}
The `layer.filter{}` object will be created if undefined when a layer is decorated.

`layer.filter.current{}` stores the currently applied filter to a layer. Current filter can be modified or removed through the `layer.view` filter panel.

The XYZ sqlFilter.js module will turn JSON filter into SQL [Postgres] filter expression.

### gte (greater than or equal) filter
A gte filter will pass records where the filter field has a numeric value which is equal or greater than filter value. In a `gt` filter the value must be greater than.

``` json 
"field": {
  "gte": 10000
}
```
```SQL
WHERE "field" >= 1000
```

### lte (lesser than or equal) filter
A lte filter will pass records where the filter field has a numeric value which is equal or lesser than filter value. In a `lt` filter the value must be lesser than.

``` json 
"field": {
  "lte": 10000
}
```
```SQL
WHERE "field" <= 1000
```

### in [array] filter
Table records will be passed if the field value is in the filter array.

``` json 
"field": {
  "in": ["A", "B", "C"]
}
```
```SQL
WHERE "field" = ANY(['A', 'B', 'C'])
```

### ni (not in [array]) filter
Table records will be passed if the field value is not in the filter array.

``` json 
"field": {
  "ni": ["A", "B", "C"]
}
```
```SQL
WHERE NOT "field" = ANY(['A', 'B', 'C'])
```

### match filter
The match filter will pass if a string matches an ILIKE expression.

``` json 
"field": {
  "match": "st pauls"
}
```
```SQL
WHERE "field" ILIKE 'st pauls'
```

### like filter
Similar to the match filter, the like filter will add a wildcard character to the filter expression.

``` json 
"field": {
  "like": "st"
}
```
```SQL
WHERE "field" ILIKE 'st%'
```

### boolean filter
A record will pass the filter expression if the boolean field value matches the filter.

``` json 
"field": {
  "boolean": true
}
```
```SQL
WHERE "field" IS true
```

### null filter
A record will pass the filter expression if the field value is (or is not [false]) null.

``` json 
"field": {
  "null": true
}
```
```SQL
WHERE "field" IS NULL
```

## .qID
Requests to the Location API require the field name for a unique location identifier.

## .table
The table name for the layer data at rest.

## .tables{}
Instead of the `layer.table` a `layer.tables{}` configuration object can be assigned to the JSON layer. The keys in the tables object representing an integer zoom level. The key-value is the table name for the keyed zoom level. A `null` value as the smallest or largest zoom key-value will make the layer unavailable at or beyond that zoom level. Without a null value the last defined table name in the tables object will be used.

```json
{
  7: null,
  8: "schema.table_1",
  9: "schema.table_2",
  10: "schema.table_3",
  11: null
}
```

## .geom
The field name which stores the feature geometries in the layer table.

## .geoms{}
Instead of the `layer.geom` a `layer.geoms{}` configuration object can be assigned to the JSON layer. The keys in the geoms object representing an integer zoom level. The key-value being is the feature geometry field name for the keyed zoom level. The smallest or largest zoom level key-value will be assigned as geometry field in requests which are outside the specified zoom level range.

```json
{
  8: "geom_50m",
  9: "geom_10m",
  10: "geom"
}
```

## .srid
The SRID/EPSG projection code for the layer geometry field.

## .[custom]{} layer plugin
Any layer keys are checked against the `mapp.plugins{}` and `mapp.layer{}` methods when a layer is decorated. The decorated layer object which must have a mapview property is provided as only argument to the plugin/layer method.

## .deleteLocations
The `deleteLocations: true` flag indicates whether a location can be deleted from the layer's dataset.

## .draw{}
Entries in the `.draw{}` configuration define which types of geometry are created by the mapview draw interaction.

A `.label` value can be assigned to each drawing method. The label will be displayed as button text which toggles the drawing interaction.

``` json 
"draw": {
  "polygon": {
    "label":"Add New Polygon"
  }
}
```

### .point
Creates a single point geometry.
There are no additional configuration keys for the point geometry draw interaction.

### .line
Creates a single linestring geometry.

### .polygon
Creates a single polygon geometry.

### .rectangle
Creates a single rectangular polygon by defining two opposing corner points.

### .circle_2pt
Creates a single circular polygon by defining the centre and a point on the circle edge.

### .circle
Creates a single circular polygon from a centre point and parameters that describe the extent of the circle.
Default params for the circle configuration panel can be overwritten.

```json
"circle": {
  "units": "meter",
  "radius": 100,
  "radiusMin": 1,
  "radiusMax": 1000
}
```

### .locator
Creates a single point geometry on the current locator position.
There are no additional configuration keys for the rectangle geometry draw interaction.

### .[custom]{} layer.draw plugin
A custom draw method can be created by assigning the method to `mapp.ui.elements.drawing{}`.

## .format
The `layer.format` defines the nature of a layer when being added to a mapview and decorated.

### MVT (Mapbox Vector Tile)
The layer data is provided as tiles in the Mapbox Vector Tile format. Requests to the XYZ Layer API must reference the tile using /zoom/x/y slippy tile name. Tiles maybe cached in the `.mvt_cache` table. Cached tiles may not be used with layer filter and dynamic feature properties.

MVT features can have any geometry type.

MVT feature geometry must be `SRID:3857`.

``` json 
"format": "mvt",
"mvt_cache": "table_name",
```

### WKT (Well Known Text)
The WKT format is more compact than [Geo]JSON. No keys are provided in the response from a WKT query. All features are provided as a Well Known Array with the feature ID being the first and the WKT geometry value, the second array value. All subsequent values are field values in the order of the fields array as request parameter.

WKT layer data is requested without a viewport from the XYZ Query API. Changing the viewport will not require for additional data to be loaded, but layer data must be requested again if the current layer filter are changed.

#### .cluster{}
Features maybe clustered in the mapview by defining the `cluster.distance` as integer [pixel]. The `cluster.label` field will be displayed in the popup to get a location from multiple possible in a cluster.

``` json 
"format": "wkt",
"cluster": {
  "distance": 30, //pixel
  "label": "field" 
}
```

### GeoJSON
GeoJSON datasets are more verbose with all properties for each feature keyed in the `feature.properties{}` object. The GeoJSON format supports all geometry types and projections.

GeoJSON data is requested without a viewport from the XYZ Query API. Changing the viewport will not require for additional data to be loaded, but layer data must be requested again if the current layer filter are changed.

#### .properties{}
The `layer.properties` object defines which feature properties are assigned by the XYZ layer query. The field defined as key is assigned as the key-value to the feature properties in the Query API response. A query template will be used instead of the field name if the key matches a [query] template in the `workspace.templates{}`.

#### .cluster{}
Features maybe clustered in the mapview by defining the `cluster.distance` as integer [pixel]. The `cluster.label` field will be displayed in the popup to get a location from multiple possible in a cluster.

``` json 
"format": "geojson",
"properties": {
  "field": "as"
}
"cluster": {
  "distance": 30, //pixel
  "label": "field"
},
    
```

### Cluster
The [point] cluster format allows to query the viewport in larger dataset with point geometries in a cartographic projection [not lat/lng].

Data must be requested from the XYZ API whenever the viewport or current layer filter are modified. Features will be clustered in the database query by grid aggregation. The individual features are not identifiable within the cluster feature. The cluster feature has a count property which is the number of aggregated features. In order to get a location from a cluster feature it is necessary to query the ids and the referenced `cluster.label` for the n [count] nearest features to the cluster feature's x/y origin.

The `cluster.resolution` for the grid aggregation is a fraction of the average tile length at a given zoom level [z param].

A hex grid aggregation will be applied if the `cluster.hexgrid` flag is set.

The mapview render will fade the layer while requesting new data if the `cluster.fade` flag is set.

The `cluster.label` field will be displayed in the popup to get a location from multiple possible in a cluster.

``` json 
"format": "cluster",
"cluster": {
  "resolution": 0.1,
  "label": "field", 
  "hexgrid": true,
  "fade": true
}
```

## .queryparams{}
The `layer.queryparams` will be used assigned to layer queries and to location `entry.queryparams{}`. The `locale.queryparams{}` will be assigned to the `layer.queryparams{}`.

## .style{}
The style object defines how layer features are styled.

### .default{}
The default style will be applied to every feature in a dataset. Other style objects will be assigned to this default style before sending the style object to the feature render.

``` json
"default": {
  "fillColor": "#d9d9d9",
  "fillOpacity": 0.5,
  "strokeWidth": 0.01,
  "strokeColor":"#d9d9d9"
}
```

### .highlight{}
A highlight styling can be provided which is used when you hover over a geometry. This is useful to let the client know which geometry they are selecting. 

``` json  
 "highlight": {
  "fillColor": "#DBD56E",
  "strokeColor": "#000",
  "strokeWidth":1,
  "fillOpacity": 0.7,
  "scale": 1.3
}
```

### .cluster{}
The cluster style is applied to features which account for multiple locations in close proximity which form a location cluster.

If the default styling is an SVG and the cluster as a non-SVG, make sure to add `svg: null` to the cluster object to allow this. You can provide `clusterScale: null` if you wish for the cluster to be a single size, and not resize based on how many points are within it.

``` json
"cluster": {
  "clusterScale": 0.8
}
```

### .label{}
Label can be used to display feature properties as text elements in the mapview.

#### .title
The `label.title` will be displayed in the dropdown to switch the label or as title for the display toggle with a single label.

#### .display
Whether the label is displayed by default.

#### .field
The feature property to be displayed as label.

#### .count
Whether the location count should be displayed on cluster features which do not have a single property value.

#### .font
The size and font family to use. Defaults to `"12px sans-serif"`.

#### .fillColor
The font colour.

#### .strokeColor & .strokeWidth
The colour and width of a halo for the text.

#### .minZoom & .maxZoom
Limits the zoom level range at which the label can be displayed.

#### .offsetX & .offsetY
The offset of the text from the feature geometry [centre].

``` json
"label": {
  "field": "name",
  "title": "Toggle Label Display",
  "display": true,
  "overflow": true,
  "count": true,
  "font": "12px sans-serif",
  "fillColor": "#ee4b2b",
  "strokeColor": "#fff",
  "strokeWidth": 3,
  "minZoom": 9,
  "maxZoom": 15,
  "offsetX": -10,
  "offsetY": 10
}
```

### .labels{}
A `label{}` config with the key matching a `style.label` string will be assigned as default, otherwise the first of multiple `style.labels{}` will be assigned as `style.label{}` when the layer is decorated.

### .hover{}
The `style.hover{}` config object defines a feature hover method. `mapp.layer.featureHover()` will be defined as `style.hover.method()` if not already defined.

#### .method{}
The hover method receives the feature, and layer as arguments from the `mapview.highlight` interaction.

#### .display
The display flag controls whether the query in the default `featureHover()` method will be executed.

#### .field
The field will be provided as parameter for the default infotip query template.

#### .query
The query template for the `featureHover()` method. Defaults to the 'infotip' template.

#### .title
The title for the hover interface in the layer style panel.

### .hovers{}
A `hover{}` config with the key matching a `style.hover` string will be assigned as default, otherwise the first of multiple `style.hovers{}` will be assigned as `style.hover{}` when the layer is decorated.

### .theme
A layer can be styled according to its features' property values. The `theme.type` defines the lookup method for a style to be assigned to the layers default style for a feature.

*A theme will be assigned from `style.themes{}` if the theme key matches a `style.theme` string value.*

#### .title
The theme title will displayed in theme legend or themes dropdown. The `style.themes{}` key will be assigned as name if not implicit. It is recommended to use simple keys for all themes in favour of assigning a theme name for display.

#### .meta
The meta value will be rendered as innerHTML in legend element below the title.

#### .field / template
The field which must be assigned as a feature property in the layer data. Depending on the theme type the feature style will be assigned from a lookup in the `theme.cat{}` or `theme.cat_array[]`. A query template will be used in the dataset query if the field matches a `workspace.templates{}` key.

#### .type: "categorized"
A categorized theme can be used to assign a style object from a `cat{}` where the cat key matches a feature's [field] property value. The cat `.label` can be set for display in the theme legend. Keys must be decoded in order to be matched with field values that contain special characters. e.g. "Red%20%26%20Blue" instead of "Red & Blue".

``` json
"type": "categorized",
"field": "colour",
"cat": {
  "red": {
    "label": "Red"
    "style": {
      "fillColor": "#f00"
    }
  },
  "green": {
    "label": "Green"
    "style": {
      "fillColor": "#0f0"
    }
  },
  "blue": {
    "label": "Blue"
    "style": {
      "fillColor": "#00f"
    }
  }
}
```

#### .type: "graduated"
A graduated theme can be used to assign a style object from a `cat_array[]` entry where feature's [field] property value is below the entry `.value`.
* The `legend` object allows the legend to be styled differently. <br>`layout:flex` will turn the legend into a flexbox instead of grid.<br>`alignContents` will allow the contents to be aligned.<br>`horizontal: true` will turn the legend from vertical to horizontal.<br>`nowrap: true` will force all legend entries onto one line, rather than wrapping.
``` json
"type": "graduated",
  "legend": {
        "layout": "flex",
        "alignContents": "centered",
        "horizontal": true,
        "nowrap": true
},
"field": "rank",
"cat_arr": [
  {
    "value": 0,
    "label": "Nought",
    "style": {
      "fillOpacity": 0.1
    }
  },
  {
    "value": 10,
    "label": "below 10",
    "style": {
      "fillOpacity": 0.3
    }
  },
  {
    "value": 100,
    "label": "10 to 100",
    "style": {
      "fillOpacity": 0.6
    }
  },
  {
    "value": 999999999,
    "label": "above 100",
    "style": {
      "fillOpacity": 1
    }
  }
]
```

#### .type: "distributed"
A distributed theme will assign style objects from the `.cat_array[]` array in a manner the reduces the likelihood of the same style being applied to neighbouring features. The theme method will distribute each style equally among the layer features.

``` json
"type": "distributed",
"cat_arr": [
  {
    "fillColor": "red"
  },
  {
    "fillColor": "green"
  },
  {
    "fillColor": "blue"
  }
]
```

### .themes{}
Multiple `theme{}` configurations can be provided as `layer.style.themes{}`. With `layer.style.theme` defined as a string value a theme with matching key will be assigned as default when the layer is decorated. Otherwise the first entry will be assigned as the default theme. The theme can be changed with a dropdown input in the layer style panel.

# Style

## style{}

### .icon{}

#### .type

`type: "target"`

`type: "diamond"`

`type: "dot"`

`type: "svg"`

`type: "template"`

### .icon[]
The icon style may be providered as an array with the first entry being rendered first and subsequent icon entries being rendered on top.

# Location
A location is associated with the features that make up a layer. It is possible to get a location from the XYZ Location API by sending a request providing the `locale`, `layer`, and a location's unique ID.

## .infoj[entry]
The infoj is the term used to describe the information we provide in the left-hand panel of the map window when you click on a geometry. This is an array of objects that make up what the user wishes to see. 

### .field

### .fieldfx
Fieldfx allows you to alter the value displayed in the infoj. This is particularly useful if you wish to apply formatting to a number, convert values or change the field `"ROUND(numeric_value,2)"`. This can be provided as an SQL query, but must all be provided on a single line. If you wish to provide an SQL query, you must ensure the `WHERE` clause includes `WHERE id= $1`.

```SQL
SELECT ROUND(numeric_value2,2) FROM table_2 LEFT JOIN table_1 ON t1.id = t2.id WHERE id=$1
```

### .query
The query template to use for a query which will populate the `entry.value`

### .queryparams{}
The queryparams are used to create the url params for a request to the Query API. The `layer.queryparams{}`, and `locale.queryparams{}` will be assigned to the `entry.queryparams{}`.

### .run / .queryCheck
A query will be run by the infoj process and the response will be assigned as `entry.value` before the `entry.type` method is called.

### .value
The `entry.value` will be populated from the field or fieldfx value in location get response, or from a `entry.query` response.

### .title

### .inline
You can display infoj fields as inline using ```inline: true```, which means they will display in a 2x1 grid on the row in the infoj, with the title and field information on the same row. 
If you do not provide ```inline: true``` it will be set to ```false``` (default) which means they will display underneath the infoj field title. 

### .prefix
Prefix allows you to add a prefix to the start of the field value in the infoj. This is useful if you are displaying currencies.
```prefix: '£' ```

### .suffix
Suffix allows you to add a suffix to the end of the field value in the infoj. This is useful if you are displaying percentages.
```suffix: '%' ```

### .group
You can put infoj objects into a group to help break up the information. You must provide a group name to do this, which will be displayed above the first infoj object with that group associated to it.

#### .expanded
The group drawer will be expanded if any of the entries which are added to a location view group have the `.expanded: true` flag set.

### Hiding Fields
You may wish to hide fields from display to the user, perhaps they are used just in a report or they are used in a thematic.
<br> You can also hide fields based on conditions, such as ```skipNullValue``` and ```skipFalsyValue```.
#### skipEntry
```skipEntry: true``` will skip this entry from being generated in the ```infoj``` completely. 
<br> This can be useful for report creation, as we may create ```dataview``` on a ```layer.json``` we wish to refer to in a report.

#### CSS class: display-none
```class:'display-none'``` will hide the field from the users view using CSS, but in contrast to ```skipEntry``` this field is generated, and just not displayed.

#### Skip Null Values
```skipNullValue: true``` will skip the display of an infoj field in which the field value is ```null``` or ```NaN``` or is empty.
The default is ```skipNullValue: false``` meaning these fields with ```null``` or ```NaN``` or empty fields will still be displayed.

#### Skip Falsy Values
```skipFalsyValue: true``` will skip the display of an infoj field in which the field value is ```0``` or ```false``` or is empty.
The default is ```skipFalsyValue: false``` meaning these fields with  ```0``` or ```false``` or empty fields will still be displayed.

### .filter
If a filter is taking a long time to load on the MAPP instance and it is a numeric or integer field - apply the max and min settings and make sure to apply an index to that field on the table on the database.

#### Numeric
Creates a slider bar and manual input box to filter numeric values that are greater than and less than the provided values. For numeric filters specifying the min and max makes the filter query faster as it saves two calculations on the data. Although min and max are not a requirement for ```field``` definitions there are mandatory for ```fieldfx``` definitions.  
``` json
"filter": {
        "type": "numeric",
        "min": 123.45678,
        "max": 123456.78
      }
```

#### Integer
Creates a slider bar and manual input box to filter integer values that are greater than and less than the provided values. Only works if the field to be filtered on is of ```type: integer```, For numeric filters specifying the min and max makes the filter query faster as it saves two calculations on the data. Although min and max are not a requirement for ```field``` definitions there are mandatory for ```fieldfx``` definitions.  
``` json 
"filter": {
        "type": "integer",
        "min": 123,
        "max": 123456
      }
```

#### Match
Creates a free text box that will filter on exactly what is provided in the text box with the database field value.
<br>By default this will search for your search term only ```search_term```.
<br> To search for the search term and anything before it, add ```leading_wildcard: true```. This will search for ```%search_term```.

``` json  
"filter": {
        "type": "match"
      }
```

#### Like
Creates a free text box that will filter the database field value where the value contains the data provided in the free text box. 
<br>By default this will search for your search term and a wildcard for anything following it ```search_term%```.
<br> To search for the search term anywhere in the field, add ```leading_wildcard: true```. This will search for ```%search_term%```.

``` json  
"filter": {
        "type": "like"
      }
```

#### In
Returns all distinct values from the database field, removing the need to hard-code them in the configuration. 
<br>You can also specify to use a dropdown here rather than checkboxes.

``` json  
"filter": {
        "type": "in",
        "distinct": true,
        "dropdown": true
      }
```

#### Datetime
Provides a filter using a calendar which includes both the date calendar and date time.

``` json  
"filter": {
        "type": "datetime"
      }
```

### .objectAssignFromField
This allows you to use a query to build a json_object that can then be passed into an object in the `infoj`.

This is particularly useful if you wish to define the title using values that may change (ie you wish to display the year from a year field that can be updated). 

Here, you first create an `infoj` object to define the title, and set it to display-none (so the user cannot see). This `infoj` object will have a fieldfx to create the json object.

Then, you create a second `infoj` object for the field value (perhaps a count for a year), and assign the objectAssignFromField to this.

This will then assign your title object to the `infoj` object.

If you wish to use the field from this within a filter you will need to provide a label for the filter within the filter block.

``` json 
{
  "field": "pass_yr_minus_1_title",
  "fieldfx": "json_build_object('title',  concat(('April ',(current_year - 2)))",
  "type": "json",
  "class": "display-none"
},
{
  "field": "pass_yr_minus_1",
  "objectAssignFromField": "pass_yr_minus_1_title",
  "type": "integer",
  "inline": true,
  "filter": {
    "title": "Passengers (past year)",
    "type": "numeric"
  }
}
```

### .type:"[custom]"{} location entry plugin
A plugin may add a custom entry method to `mapp.ui.locations.entries{}`. These entry methods behave the same as any entry method and will receive the entry itself as only argument. The location, layer, and mapview can all be inferred from the entry object.

#### Key
```type: key```  This will add the layer name as a label to the location in the top right of the infoj when you click on the geometry. 

 ```json 
{
  "type": "key"
} 
```

#### Pin
```type: pin``` This will create a labelled and coloured pin (A,B,C etc) when you click on a geometry. 
<br>Within an infoj object of ```type: pin``` you must provide a fieldfx of the X and Y coordinates of the geometry. 
<br> For Point (cluster) Geometries 
<br>``` fieldfx: ARRAY[ST_X(geom_p_4326), ST_Y(geom_p_4326)]```
<br> For Polygon (mvt) Geometries   <br>```ARRAY[ST_X(ST_PointOnSurface(geom_4326)),ST_Y(ST_PointOnSurface(geom_4326))]```

 ```json   
{
  "type": "pin",
  "field": "pin",
  "fieldfx": "ARRAY[ST_X(geom_p_4326), ST_Y(geom_p_4326)]"
} 
```

#### Integer
```type: integer``` This will remove decimal places and add a comma as a thousand separator (1000 becomes 1,000).

``` json 
{
  "field": "field_name",
  "type": "integer"
} 
```

#### Numeric
```type: numeric``` This will keep the number as it exists on the database.

``` json 
{
  "field": "field_name",
  "type": "numeric"
} 
```

#### Date
`type: date`  Adds a date `infoj` entry. <br>Database field must be of type bigint.
```json 
{
      "field": "date",
      "title": "Date",
      "type": "date"
}
```

#### Date Time
`type: datetime` Adds a datetime `infoj` entry. <br>Database field must be of type bigint.
``` json 
{
      "field": "date",
      "title": "Date",
      "type": "datetime",
      "locale": "en-UK",
      "options": {
        "year": "numeric",
        "month": "2-digit",
        "day": "2-digit"
      }
}
```

#### Time
`type: time` Adds a time`infoj` entry. <br>Database field must be of type numeric or varchar.
``` json 
{
     "title": "Time",
     "field": "time_field",
     "type": "time"
}
```

#### Streetview
```type: streetview``` This will add a Google Streetview object to the infoj for that location.

``` json 
{
  "type": "streetview"
} 
```

#### Report
```type: report``` This will add a hyperlink to the text and a report icon on the infoj entry. 
<br>Within an infoj object of ```type: report``` you must provide a template for the html report. ```template:'report_name'```

``` json 
{
  "field": "field_name",
  "type": "report",
  "report": {
    "template": "city_report"
  }
} 
```

#### HTML
```type: html``` This will allow you to output HTML directly into the infoj field. <br>This is useful as we can use this to control colouring, and text-formatting of information in the infoj for that field.

``` json 
{
  "field": "field_name",
  "type": "html",
  "fieldfx": "CONCAT('<a href=',field,'>Hyperlink</a></span>')"
}
```

#### Title
```type: title``` This will allow you to just define a title as that infoj entry.<br>There is an optional `css_title` key that can be used to control the styling of the title.

``` json 
{
  "type": "title",
  "title": "This is a title",
  "css_title": "font-weight:400"
}
```

#### Textarea
```type: textarea``` This will expand the output to ensure the whole data within that field is shown.

``` json 
{
  "field": "field_name",
  "type": "textarea"
}
```

#### Images
`type: images` This will allow you to display images in the infoj.
You must provide the `cloudinary_folder`, which is the folder on Cloudinary to store the image into.
You should also have a `CLOUDINARY_URL` key in the `env` settings of the application. 
``` json 
{
  "field": "field_name",
  "type": "images",
  "cloudinary_folder": "folder_name"
}
```

#### Dataview
```type: dataview``` This will allow you to output a chart or table to the infoj, tabview or a HTML location within a custom view (report).

##### Table Infoj Dataview

A Table Dataview returns a table. This uses the [Tabulator Package](http://tabulator.info/docs/5.4/format) to do so, please refer to the documentation for table formatting options.<br> Further Dataview Functionality may be present in the [Dataview Section](https://github.com/GEOLYTIX/xyz/wiki/Configuration#layer-dataview).

``` json 
     {
      "label": "Table Infoj Dataview",
      "type": "dataview",
      "target": "location",
      "query": "query_name",
      "queryparams": {
        "id": true,
        "table": true,
        "filter": true
      },
      "table": {
        "layout": "fitColumns",
        "columns": [
          {
            "title": "Field",
            "field": "field"
          },
          {
            "title": "Value",
            "field": "value",
            "formatter": "toLocaleString"
          }
        ]
      }
    }
```
Here we can provide:

* ```label```(optional) - This generates a checkbox with the name in the infoj, without the label the dataview cannot be toggled on/off.
* ```target``` - This can be tabview (the tab at the bottom of the MAPP), location (the infoj), or a HTML location ('html-dataview'). <br> The HTML location is used when we wish to draw a chart directly into a report.
* ```SkipEntry: true```(optional) - This is used when we wish to skip the drawing of the chart, this is used when we want to draw a dataview to a HTML location within a report. 
* ```queryCheck: true```(optional) - This will check whether the query for the dataview returns data, and if not will disable the checkbox if one is provided, or hide the dataview from display. 
* ```display: true```(optional) - This will set the dataview to automatically display, the default is false.
* ```queryparams``` - This provides the parameters you wish to pass to a query. 
<br> This is typically ```id: true``` to select just information for a particular location.
<br> You can also provide ```table: true``` which will provide the table defined on the layer. This is especially useful when using a template but defining the table for each locale within the layer.json. <br> This requires the SQL query to contain ```FROM ${table}``` to ensure it only returns information from the relevant table location.
<br> You can provide ```filter: true``` which will pass the filters selected on the layer to the query. This requires ```WHERE true ${filter}``` to be added to the query.
* ```formatter: toLocaleString```- This will add thousand separators to the number (1000 becomes 1,000).

##### Chart Infoj Dataview

A Chart Dataview returns a chart. This uses the [ChartJS Package](https://www.chartjs.org/docs/latest/) to do so, please refer to the documentation for chart formatting options.<br> Further Dataview Functionality may be present in the [Dataview Section](https://github.com/GEOLYTIX/xyz/wiki/Configuration#layer-dataview).

``` json
 {
    "label": "Chart Infoj Dataview",
    "type": "dataview",
    "display": false,
    "target": "location",
    "query": "query_name",
    "queryparams": {
      "id": true,
      "table": true, 
      "filter": true
    },
    "chart": {
      "options": {
        "aspectRatio": 1.4,
        "indexAxis": "x"
      }
    }
 }
```
Here we can provide:

* ```label```(optional) - This generates a checkbox with the name in the infoj, without the label the dataview cannot be toggled on/off.
* ```target``` - This can be tabview (the tab at the bottom of the MAPP), location (the infoj), or a HTML location ('html-dataview'). <br> The HTML location is used when we wish to draw a chart directly into a report.
* ```SkipEntry: true```(optional) - This is used when we wish to skip the drawing of the chart, this is used when we want to draw a dataview to a HTML location within a report. 
* ```queryCheck: true```(optional) - This will check whether the query for the dataview returns data, and if not will disable the checkbox if one is provided, or hide the dataview from display. 
* ```display: true```(optional) - This will set the dataview to automatically display, the default is false.
* ```queryparams``` - This provides the parameters you wish to pass to a query. 
<br> This is typically ```id: true``` to select just information for a particular location.
<br> You can also provide ```table: true``` which will provide the table defined on the layer. This is especially useful when using a template but defining the table for each locale within the layer.json. <br> This requires the SQL query to contain ```FROM ${table}``` to ensure it only returns information from the relevant table location.
<br> You can provide ```filter: true``` which will pass the filters selected on the layer to the query. This requires ```WHERE true ${filter}``` to be added to the query.

#### Geometry
```type:geometry``` This will allow you to output a geometry onto the map and toggle its display from the infoj. 
<br>Within an infoj object of ```type: geometry``` you must provide a fieldfx of the geometry. ```fieldfx: ST_asGeoJSON(geom_4326)```

``` json 
{
  "label": "Label",
  "field": "field_name",
  "fieldfx": "ST_asGeoJson(geom_4326)",
  "type": "geometry",
  "style": {
    "strokeColor": "#e65100",
    "fillColor": "#e65100",
    "strokeWidth": 2,
    "fillOpacity": 0.2
  }
}
```

#### MVT Clone
`type: mvt_clone` allows you to create an infoj object from a different `format: mvt` layer. 
<br>To use this, you must have a `layer.json` in the `workspace.json` that you wish to copy the thematic from. 
<br>This infoj object will then create a tickbox and the thematic from the other `layer.json` when you select the location. 
* `zIndex` (optional) - This allows control of the order of drawing. If the `zIndex` for the `type: mvt_clone` is higher than for the geometries on the location, then the `type:mvt_clone` thematic will be drawn on top. 
* `display` (optional) - When set to `true` the thematic will load automatically when you click on a location.
* `layer` - This is the layer that you wish to clone the thematic from.
* `label` - This is the label associated with the checkbox in the infoj.
* `query` - This is a query to select only the relevant geometries from the same table as is used in the layer to clone. <br> For instance if you click on a polygon and want to clone the thematic for hexagons that have a polygon_id associated to them, the query would be `SELECT hexagons FROM table WHERE polygon_id=%{id}`.
* `queryparams` - This is the parameters for the query.
* `theme` - This is the theme you wish to clone from the layer, just copy it from the `layer.json` file directly. 

``` json 
{
  "type": "mvt_clone",
  "zIndex": 99,
  "display": true,
  "layer": "footfall_2021",
  "label": "Footfall Count",
  "query": "footfall_rp",
  "queryparams": {
    "id": true
  },
  "theme": {
    "type": "graduated",
    "field": "glx_ff_21",
    "cat_arr": [
      {
        "value": "0",
        "label": "0 - 5,000",
        "style": {
          "fillColor": "#8BB9E4"
        }
      },
      {
        "value": "5000",
        "label": "5,000 - 25,000",
        "style": {
          "fillColor": "#a1ccbd"
        }
      }
    ]
  }
}
```

#### Update Entry
`type: update_entry` allows you to set the email address of the client who last edited a subset of fields of a location on the database.

``` json
{
  "type": "update_entry",
  "params": {
      "update_field": "last_change_user",
      "include_if_updated": ["site_name","comments"]
  }
}
```

You must provide: 
* ```params``` which contains the ```update_field``` that you wish to store the email address into. 
* ```params``` which contains the ```include_if_updated``` which is a list of all the fields that IF updated, cause the ```last_change_user``` field to update. <br>Any other fields that are updated, will NOT cause the ```update_field``` to change. 

### .edit
Editing is possible on locations, so the user could for instance alter a field name, add a comment or move a geometry and this would be stored to the database.

Adding `toggleLocationViewEdits: true` will add a spanner to the location entry that can be toggled for editing.

This is particularly useful if any of your fields use formatting or `fieldfx`.

This should be used as the default as it is much neater for the user.

It is also possible to edit field values within a location, and save these to the database.

``` json 
"edit": true
```

#### Modifying Geometry
If you wish to edit geometry, then we must specify this in the `edit` object.

``` json 
  "infoj": [
     {
      "type": "geometry",
      "display": true,
      "field": "geom_p_4326",
      "fieldfx": "ST_asGeoJSON(geom_p_4326)",
      "edit": {
        "geometry": true
      }
    }
  ]
```

##### ModifyBtnOnly
* When you edit a geometry, you open up a panel to click modify geometry and then an extra button. 
* To avoid this, you can specify `ModifyBtnOnly` as true, which will give the user a single click to modify geometries.
* The added benefit of this is that you can control the label defined on the button, giving the user a tailored label rather than the default 'Modify Geometry'.

``` json
"edit": {
    "geometry": true,
    "modifyBtnOnly": {
        "label": "Move Site"
    }
}
```

### .dependents
Dependents allow us to set certain fields to be updated when another is edited. 
<br>For instance, if the user can edit `type: geometry` we may wish to set the `type: pin` as a dependent, so that the pin is always shown in the correct location. 
<br> We also set `dependents` on a field that is not editable by the user, but will be edited via a trigger on the database side.
<br>Here you can provide an array of `field` values that you wish to reload upon changes to the field in question.
``` json 
   {
      "type": "geometry",
      "display": true,
      "field": "geom_p_4326",
      "fieldfx": "ST_asGeoJSON(geom_p_4326)",
      "dependents": ["pin","field_1","field_2"],
      "edit": {
        "geometry": true
      }
    },
```

# Dataviews
A Layer Dataview (chart or table) is linked to a particular layer. Here the query used to create the dataview would likely select all rows from the table associated with the layer.

These Layer Dataviews are created within the `dataviews` object in the `layer.json` file.

## Table [dataview]
A Table Dataview returns a table to the `tabview`. This uses the [Tabulator Package](http://tabulator.info/docs/5.4/format) to do so, please refer to the documentation for table formatting options.

```json 
 "dataviews": {
    "Dataview Name": {
              "target": "tabview",
              "display": true,
              "query": "query_name",
              "placeholder": "No Data Available",
              "queryparams": {
                "table": true,
                "filter": true
              },
              "viewport": true,
              "mapChange": true,
              "events": {
                  "rowClick": {
                        "util": "select",
                        "layer": "uk_health",
                        "zoomToLocation": true
                  },
                  "rowDblClick": {
                     "util": "select",
                     "zoomToLocation": true
                  }
              },
              "table": {
                "selectable": true,
                "layout": "fitColumns",
                "columns": [
                  {
                    "title": "Field",
                    "field": "field",
                    "headerSort": false,
                  },
                  {
                    "title": "Count",
                    "field": "value",
                    "headerSort": false,
                    "formatter": "toLocaleString"
                  }
                ]
              }
}
```
Here we can provide: 
* `Dataview Name` - This generates a checkbox with the name provided in the Dataviews pane of the layer.
* `target: tabview` - This generates the dataview in the bar on the bottom of the MAPP window.
* ```display: true```(optional) - This generates the dataview and but hides it from display. By default this is ```false```.
* ```placeholder```(optional) - This will display the text string to the user when no data is returned.
* ```selectable: true```(optional) - This will allow the rows to be highlighted on hover <br> This must be provided inside the ```tables``` object, and the query used must return an id column.
* ```selectable: true``` must also be paired with the ```events``` object. 
* ```events``` - This allows you to provide any Tabulator event and a function to run when that event occurs.
 <br> Typically we would want to provide ```rowClick: select``` which would perform a function on a single click.
 <br> If we wish to return a location from a different layer (cross-layer selection), then within the event we need to provide the key of that layer (uk_health in the example above), otherwise it will just return the location within the current layer. 
<br> We can also provide on double click to select and also zoom to that location. 
* ```viewport: true```(optional) - This will only return locations within the viewport (the map window) display. <br> The query must contain `WHERE true ${viewport}' for this to work.
* ```mapChange: true```(optional) - This will refresh the dataview each time you stop zooming or panning in the map display display.
* ```queryparams``` - This provides the parameters you wish to pass to a query. 
<br> You can provide ```table: true``` which will provide the table defined on the layer. This is especially useful when using a template but defining the table for each locale within the layer.json. <br> This requires the SQL query to contain ```FROM ${table}``` to ensure it only returns information from the relevant table location.
<br> You can provide ```filter: true``` which will pass the filters selected on the layer to the query. This requires ```WHERE true ${filter}``` to be added to the query.
<br>But can provide whatever we want, perhaps a ```table``` or ```filter: true``` to ensure all filters are applied to the dataview.
* ```formatter: toLocaleString```- This will add thousand separators to the number (1000 becomes 1,000).

#### HeaderFilters 
headerFilters are provided to allow the user to filter the information in the Tabulator tables. 
<br> We have 3 headerFilters: 
* `set`
* `numeric` 
* `like` 
* `date`

##### Set 
This returns a dropdown with multiple options of which any number can be selected. 
``` json 
  {
                    "title": "Field",
                    "field": "field",
                    "headerFilter": "set",
                    "headerFilterParams": {
                       "placeholder": "Select to Remove",
                       "distinct": true,
                       "layerFilter": true,
                       "type": "ni"
                     }
   }   
```
The headerFilterParams allow you to provide: 
* A placeholder that is used on the dropdown on initial load. 
* `distinct: true` which will return all values in that field on the database. 
* You may also provide `options: ["A", "B"]` instead of `distinct:true`. 
* `layerFilter: true` which will update the map with the filters applied within the table.
* `type: ni` which will remove from the table those values selected. The default is `type: in`.

##### Numeric 
This returns two input boxes Min and Max for numeric filtering.
``` json 
  {
                    "title": "Field",
                    "field": "numeric_field",
                    "headerFilter": "numeric"
              
   }   
```

##### Like
This returns a free text box for filtering.
``` json 
  {
                    "title": "Field",
                    "field": "field",
                    "headerFilter": "like"
              
   }   
```

##### Date
The field to use this on must be of type `bigint`.
This returns two input boxes Min and Max for date filtering.
A full list of formatterParams for dates can be found [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat).

``` json 
{
    "title": "Field",
    "field": "date_field",
    "headerFilter": "date",
    "formatter": "date",
    "formatterParams": {
        "options": {
            "year": "numeric",
            "month": "numeric",
            "day": "numeric"
        }
    }
}
```

## Chart [dataview]
A Chart Dataview returns a table to the ```tabview```. This uses the [ChartJS Package](https://www.chartjs.org/docs/latest/) to do so, please refer to the documentation for chart formatting options.

```json 
   "Dataview Name": {
              "target": "tabview",
              "display": true,
              "query": "query_name",
              "queryparams": {
                "table": true,
                "filter": true
              },
      "chart": {
        "options": {
          "aspectRatio": 1.4,
          "indexAxis": "x"
        }
      }
    }
```
Here we can provide: 
* ```Dataview Name``` - This generates a checkbox with the name provided in the Dataviews pane of the layer.
* ```target: tabview``` - This generates the dataview in the bar on the bottom of the MAPP window.
* ```display: true```(optional) - This generates the dataview and but hides it from display. By default this is ```false```.
* ```queryparams``` - This provides the parameters you wish to pass to a query. 
<br> You can provide ```table: true``` which will provide the table defined on the layer. This is especially useful when using a template but defining the table for each locale within the layer.json. <br> This requires the SQL query to contain ```FROM ${table}``` to ensure it only returns information from the relevant table location.
<br> You can provide ```filter: true``` which will pass the filters selected on the layer to the query. This requires ```WHERE true ${filter}``` to be added to the query.

# Configuration Changes in Releases
This section will outline the framework changes in each release, and what they mean for those configuring instances using the XYZ Framework.

The technical release notes can be found [here](https://github.com/GEOLYTIX/xyz/releases).

### v4.5.0 

#### Key Changes
`"type": "isoline_here"`, `"type": "mapbox"` in both the `draw` method and `infoj` entries will now require `apiKey`. [See Proxy Removal](https://github.com/GEOLYTIX/xyz/wiki/Configuration#proxy-removal)

Gazetteer module has been changed - and will need a plugin to use `google` searching now. [See Gazetteer Changes](https://github.com/GEOLYTIX/xyz/wiki/Configuration#gazetteer-changes)

#### Isoline HERE 
Isoline HERE was removed from the XYZ framework, but assuming you use a plugin for this functionality now, in v4.5.0 you will need to make some changes. All references to `type: isoline_here`, in the `draw` method will now require an `apiKey` providing, alongside any other parameters your plugin allows.

``` json
"draw": {
  "isoline_here": {
    "apiKey": "XXX"
  }
}
```

All references to `type: isoline_here`, in an `infoj` entry will now require an `apiKey` providing, alongside any other parameters your plugin allows.

``` json
"label": "Isoline Here",
"field": "iso_here",
"fieldfx": "ST_asGeoJson(iso_here)",
"type": "isoline_here",
"display": true,
"edit": true,
"params": {
  "apiKey": "XXXXX"
},
"style": {
  "strokeColor": "#f4511e",
  "fillColor": "#fff",
  "strokeWidth": 3,
  "fillOpacity": 0
}
```

##### Before Deploying - Content Security Policy
The Content Security Policy (CSP) for deployed instances will need updating to reflect this new API call. You will need to add to the connect-src before the word `workers-self` and the semi-colon paste this code `isoline.router.here.api.com`

``` json
"key": "Content-Security-Policy",
"value": "connect-src 'self' isoline.router.hereapi.com;"
```

#### Isoline Mapbox
Isoline Mapbox was removed from the XYZ framework, but assuming you use a plugin for this functionality now, in v4.5.0 you will need to make some changes. All references to `type: isoline_mapbox`, in the `draw` method will now require an `access_token` providing, alongside any other parameters your plugin allows.

``` json
"draw": {
  "isoline_mapbox": {
    "access_token": "XXX"
  }
}
```

All references to `type: isoline_mapbox`, in an `infoj` entry will now require an `access_token` providing, alongside any other parameters your plugin allows.

``` json
"label": "Isoline Here",
"field": "iso_here",
"fieldfx": "ST_asGeoJson(iso_here)",
"type": "isoline_here",
"display": true,
"edit": true,
"params": {
  "access_token": "XXXXX"
},
"style": {
  "strokeColor": "#f4511e",
  "fillColor": "#fff",
  "strokeWidth": 3,
  "fillOpacity": 0
}
```

##### Before Deploying - Content Security Policy
The Content Security Policy (CSP) for deployed instances will need updating to reflect this new API call. You will need to add to the connect-src before the word `workers-self` and the semi-colon paste this code `api.mapbox.com`

``` json
"key": "Content-Security-Policy",
"value": "connect-src 'self' api.mapbox.com;"
```

#### Entry Roles
Adding a `roles` object to any `infoj` entry will allow you to control values in that `infoj` entry. This works by merging the value you provide for that user role into the `infoj` entry. For example, you could set the `roles` object to use the `Super` role for editing only.

``` json
"title": "note_1",
"field": "note_1",
"type": "textarea",
"roles": {
  "Super": {
    "edit": true
  }
}
```

#### Gazetteer Changes

##### New Features
`maxZoom` is the limit that will zoom into the location when selected via the gazetteer.

##### Client Data Searching
The gazetteer now only supports XYZ endpoint calls - using [Client Data Gazetteer](https://github.com/GEOLYTIX/xyz/wiki/Configuration#client-data-gazetteer). 

All calls to third-party APIs within the gazetteer have been removed, and must now be provide within a plugin that can use `apiKey`.

The gazetteer now supports a `maxZoom` entry, that will limit the zoom of the `flyToLocation` method.

##### Google Searching + Extensions
It is possible to provide plugins to the gazetteer to enable searching via other third-party APIs.

The `google` search option for the gazetteer has been removed. But assuming you now use plugin for this, the configuration would be as follows.

The `key` is the api Key required to query the Google Maps API.

The `libraries` is the Google Libraries to query.

``` json
"googleMaps": {
  "key": "***",
  "v": "weekly",
  "libraries": "places"
}
```

You can add the google search back into the gazetteer with this methodology.

`provider`: "GOOGLE"`
The `"maxZoom": 10` is optional but sets a limit on how close to zoom in to locations.

`streetview` is optional but adds the streetview image to the infoj panel when selecting a location.

`options` is optional but adds a country restriction to the searching to limit responses.

``` json
"gazetteer": {
  "provider": "GOOGLE",
  "maxZoom": 10,
  "streetview": {
    "key": "***"
  },
  "options": {
    "componentRestrictions": {
    "country": "UK"
    }
  }
}
```

### v4.4.0 [11/05/2023]

#### Fieldfx in Themes Removed
Themes do no longer support `fieldfx`. A query `template` must be used to calculate a field to be used in a theme.

In the following example `theme_thematic` is defined as `"case when field is null then 0 else field*100 end"` in the workspace templates.

``` json 
"title": "Theme",
"type": "graduated",
"field": "theme_thematic",
"cat_arr": []
```

#### Merge Locale Templates
We used to put the locale set up for every locale within the `workspace.json` file in the `locales` section. It is now possible to separate the locales into separate files and provide those templates in the `templates` section of the `workspace.json` file. This helps to limit the size of the `workspace.json` file. 

``` json
"templates": {
  "uk": {
    "src": "file_path/uk.json"
  }
},
"locales": {
  "uk": {}
}
```

#### Default Locale
It is now possible to provide a default locale via the `locale` object in the `workspace.json`. This default locale will then be merged into every locale you provide in the `locales` section. This is highly useful for multi-country instances that follow a standard structure. 

#### Default Plugins
It is now possible to provide a default array of plugins via the `plugin` object in the `workspace.json`. The default plugins array will be merged into every locale you provide in the `plugins` section. This is highly useful for removing code duplication where you provide the same `plugins` array to every locale.

#### Added flexbox CSS to Legends
By default, the legend will be drawn as inline with the icon and text next to each other. However, it is now possible to use flexbox CSS to change the way this is displayed. Typically we suggest using this set up when you have a longer legend, as it fills the space better.

This is configured as follows within the `style.theme` you wish to alter the legend for:

``` json 
"style": {
  "themes": {
    "theme_key": {
      "name": "theme_name",
      "type": "categorized",
      "field": "field_namer",
      "legend": {
        "layout": "flex",
        "alignContents": "centered"
      },
      "cat": {}
    }
  }
}
```

#### Layer Z Filter
A `z_field` key has been added to the layer options. This allows you to provide a field on the database for controlling which geometries are shown.

The `z_field` on the database must be an `integer` field, and the value shown on the database is the value at which that data will begin being shown.

This is configured as follows:

```json
"z_field": "zoomlevel"
```

#### Tabulator Date Formatter and Filter
A formatter of `date` has been added to the Tabulator tables options.

This requires a `bigint` format field to be used.

A headerFilter of `date` has been added too, to subset the data shown in the table.

A full list of formatterParams for dates can be found [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat).

This is configured as follows:

``` json
{
    "field": "date_bigint",
    "title": "Date (Bigint)",
    "headerFilter": "date",
    "formatter": "date",
    "formatterParams": {
        "options": {
            "year": "numeric",
            "month": "numeric",
            "day": "numeric"
        }
    }
}
```

#### Layer.edit to Layer.draw
`layer.edit` has been replaced with `layer.delete`.

You will see a console warning for this to update if incorrectly configured. 

#### Layer.edit.delete to Layer.deleteLocation
`layer.edit.delete` has been replaced with `layer.deleteLocation`.

You will see a console warning for this to update if incorrectly configured. 

#### Labelling Modify Geometry Button and Draw Options
It is now possible to provide labels via the configuration to the ModifyBtnOnly object on an `infoj` `geometry` entry. 
This is configured as follows:

``` json
  {
            "type": "geometry",
            "display": true,
            "field": "geom_p_4326",
            "fieldfx": "ST_asGeoJSON(geom_p_4326)",
            "dependents": [
                "pin"
            ],
            "edit": {
                "geometry": true,
                "modifyBtnOnly": {
                    "label": "Move Site"
                }
            }
   }
```

You can also provide labels to the `layer.draw` types too. This is configured as follows using the `label` within the method.

``` json  
"draw": {
  "polygon": {
    "label": "Add Polygon Now"
  }
}
```

#### WKT Layer Format
`format: wkt` should now be the default layer format for point data as this is much faster than cluster.

`format: cluster` should only be used if the layer crashes when using `format: wkt`.

The configuration for this is as follows:

``` json 
"format": "wkt",
"table": "schema.table_name",
"geom": "geom_p_4326",
"srid": "4326",
"qID": "id",
"cluster": {
  "label": "field",
  "distance": 10
}
```

#### Cluster Layer Changes
`cluster_dbscan` and `cluster_kmeans` have been removed in favour of `cluster.resolution`. 

Cluster layers must now be in the 3857 projection, 4326 projection is no longer supported.

### v4.3.0 [22/03/2023]

#### MapLibre Format
The Mapbox Tiles `format:"mbtiles"` has been retired in favour of `format:"maplibre"`.

You will now see a console warning if you are still using the old format. <br>PLEASE DO NOT ignore this, and update format.

The new format is as follows:
``` json 
 "mapbox_light": {
      "format": "maplibre",
      "accessToken": "XXXXX",
      "preserveDrawingBuffer": true,
      "style": {
        "zIndex": 98,
        "URL": "mapbox://styles/XXX/XXX"
      }
    }
```

`"mbStyle": "mapbox://styles/XXX/XXX"` is replaced with:

```json
"style": {
  "URL: "mapbox://styles/XXX/XXX"
}
```

#### ObjectMergeFromEntry
This key will allow you to look up an entry type with a value, and then merge new information into this. This will allow you to provide `queryparams` directly from the workspace for example into templates. The original field you want to merge into will need to have a `objectMergeFromEntry` key with a unique value.

``` json 
"type":"dataview",
"label": "Rail Stations",
"target": "tabview",
"display": true,
"query": "query",
"objectMergeFromEntry": "regions_bus_stop_tableview",
"queryparams": {
  "id": true,
  "group_field": "stat_type",
  "table": "geodata.uk_glx_geodata_transport_rail_stations a",
  "table_geom": "a.geom_p_4326",
  "boundary_table": "geodata.uk_glx_geodata_metrics_region b",
  "boundary_geom": "b.geom_4326"
},
"toolbar": {
  "download_csv": true
},
"table": {
  "layout": "fitColumns",
  "selectable": true,
  "columns": [
    {
      "field": "count",
      "title": "Count",
      "hozAlign": "right"
    },
    {
      "field": "value",
      "title": "Category"
    }
  ]
}
```

The merging `infoj` field will need to have a `type` that is the same value as the value of the `objectMergeFromEntry`. Here, we are just merging different `queryparams` into the Rail Stations Dataview.

``` json 
"label": "Rail Stations",
"queryparams": {
  "id": true,
  "group_field": "stat_type",
  "table": "geodata.uk_glx_geodata_transport_rail_stations a",
  "table_geom": "a.geom_p_4326",
  "boundary_table": "geodata.uk_glx_geodata_metrics_region b",
  "boundary_geom": "b.geom_4326"
}
```

#### Defaults
You can now define default values for specific fields in the `edit` object of a layer. This is useful as it may potentially prevent the need for a trigger on the db-side.

``` json 
"edit": {
  "point": true,
  "delete": true,
  "defaults": {
    "field": "default_value"
  }
}
```

#### Layer Panel Ordering
You can now control the ordering of the panels shown in the layer using the `panelOrder` array. This is useful as you can control where layer plugins (Icon Scaling or Cluster Scaling for example) appear in the panel order. You MUST provide the order with the one you want at the bottom as the first entry in the array.
The default ordering is `['draw-drawer', 'dataviews-drawer', 'filter-drawer', 'style-drawer', 'meta']`

#### Edit Placeholders 
You can now provide a placeholder in the `edit` object of an infoj entry.

``` json 
"title": "title",
"field": "field_name",
"edit": {
  "placeholder": "Select from list",
  "options": ["A", "B"]
}
```

### v4.2.1 [02/03/2023]

#### infoj_skip 
The infoj_skip array allows you to define a list of keys, fields or queries to be skipped from the infoj of that layer.

```json 
"layers":{
  "layer_key":{
    "infoj_skip": [
      "field_to_skip",
      "key_to_skip",
      "query_to_skip"
    ]
  }
}
```

#### Template from Layer Key
When compiling the workspace a template object which matches the layer key will be assigned to the layer object.

``` json
"templates": {
  "layer_key": { 
    "src":"layer.json",
    "dbs": "XYZ"
  }
},
"locales": {
  "layers": {
    "layer_key":{}
  }
}
```

#### Default DBS Connection
A default `dbs` can be defined in the workspace root. This will be used as fallback if the dbs is not implicitly set for a layer, or query.

```json
"dbs": "XYZ",
"templates": {},
"locales": {}
```

#### Not In (NI) Filter
A Not In (NI) filter can now be used.

``` json 
"title": "title",
"field": "field",
"filter": {
  "type": "ni",
  "ni": ["X", "Y", "Z"]
}
```

#### Themes 
All themes must now have a title provided, they will no longer default to the layer_key.

``` json 
"themes": {
  "theme_key": {
    "title": "Theme Title",
    "type": "categorized",
    "field": "field",
    "cat": {
      "Cinema": {
        "svg": "X"
      },
      "Stadia": {
        "svg": "Y"
      }
    }
  }
}
```

#### Categoric Themes
Categoric theme keys must be encoded in order to match the feature lookup property.

e.g. The feature property "Sport & Leisure" must be encoded as "Sport%20%26%20Leisure".

``` json 
"themes": {
  "theme_key": {
    "title": "Theme Title",
    "type": "categorized",
    "field": "field",
    "cat": {
      "Cinema": {
        "svg": "X"
      },
      "Stadia": {
        "svg": "Y"
      },
      "Sport%20%26%20Leisure": {
        "label": "Sport & Leisure",
        "svg": "Z"
      }
    }
  }
}
```

#### CSV Download via Tabulator
Instead of `download_csv:true`, a configuration object must be provided for the csv download method.

``` json 
"download_csv": {
  "title": "DOWNLOAD_TITLE",
  "fields": [
    {
      "field": "field_1",
      "title": "Field 1"
    },
    {
      "field": "field_2",
      "title": "Field 2"
    }
  ]
}
```

#### Core Plugins Location Change
Plugins have been removed from the public directory and this repository. Some common plugins are hosted in the [GEOLYTIX/MAPP](https://geolytix.github.io/MAPP) repository.

#### Tabulator Clear Filters
A button has been added that you can configure to display on Tabulator tableviews that allows headerfilters to be cleared.

``` json 
"toolbar": {
   "clear_table_filters": true
}
```

### v4.2.0 [03/02/2023]

#### Cloudinary Folder
You must now provide the `cloudinary_folder` on any infoj entries that wish to store information to Cloudinary.

``` json 
"field": "images",
"type": "images",
"edit": true,
"cloudinary_folder": "dev"
```

#### edit:isoline_here parameters
On layers that have the ability to add `isoline_here` polygons, parameters you provide will override the defaults.

``` json 
"edit": {
  "polygon": true,
  "circle": true,
  "isoline_here": {
    "transportMode": "pedestrian",
    "optimizeFor": "balanced"
  },
  "delete": true
}
```

#### Provide default theme from the workspace
If you are using a templated layer but want to merge a style to the layer, you are now able to force this merged style to be the default style drawn on the layer.
This is very useful as it allows you more flexibility when using templates.
To do this, you just provide a `theme` value inside the style you are merging onto a templated layer.

``` json 
"regions_style": {
  "style": {
    "theme": "regions",
    "themes": {
      "regions": {
        "title": "Regions",
        "type": "categorized",
        "field": "regionname",
        "cat": {
          "East Midlands": {
            "style": {
              "fillColor": "#87C38F",
              "fillOpacity": 0.5
            }
          },
          "Eastern": {
            "style": {
              "fillColor": "#006666",
              "fillOpacity": 0.2
            }
          }
        }
      }
    }
  }
}
```

### v4.1.1 [13/01/2023]

#### tabulator - formatter: toLocaleString
This will add thousand separators to the number (1000 becomes 1,000).

#### Meta tag for style thematics 
You are able to provide a meta tag within style thematics to give more information.
More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration#meta-tag)

#### offsetY and offsetX for style labels
This means that you can move the location of labels - which is useful if they hide the icons in their current position. 
* offsetY will move the label on the Y axis.
<br>A negative value will move the label up from the centre of the geometry.
<br>A positive value will move the label down from the centre of the geometry.
* offsetX will move the label on the X axis.
<br>A negative value will move the label left from the centre of the geometry.
<br>A positive value will move the label right from the centre of the geometry.

More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration#labels)

### v4.1.0 [19/12/2022]

#### longClick functionality as default.
This mean that if you longClick (hold left-mouse click over overlapping geometries) then a new custom popup will appear that will return the Layer Key and the ID of any overlapping geometries.

#### table:true queryparam.
This now allows you to assign `table:true` as a `queryparams` entry, which will be passed to a query.

``` json 
"queryparams": {
  "id": true,
  "table": true,
  "filter": true
}
```

This means that queries can be more flexible - written as `select * from ${table}` rather than hard-coding the table name and needing a different query for each different table name. 

More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration#table-infoj-dataview)

#### Update Entry Plugin
This allows you to add an infoj entry that will set the email address of the client who last edited a subset of fields of a location on the database.

``` json 
"type": "update_entry",
"params": {
  "update_field": "last_change_user",
  "include_if_updated": ["site_name","comments"]
}
```
