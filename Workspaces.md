The JSON workspace defines which templates and locales are available to the XYZ host and Mapp library.

# Templates

Templates can be views, layers, queries, or modules. Templates are available to the XYZ API and will only be referenced by Mapp methods.

A template can be defined as template string key-value or loaded from a text file defined as src key-value. The src key-value may reference a local file a private cloudfront ressource, or any public URL.

## Views

Application views are html templates available to the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#viewtemplate)

e.g. https://geolytix.dev/latest/view/embedded

```js
"embedded": {
 "src": "file:public/views/embedded.html"
}
```

## Layer

Layer templates allow for the same layer to be used in multiple locales without the need to duplicate the layer JSON. The XYZ host will assign the layer JSON template to the layer JSON if referenced as layer.template key-value. Partials can be defined in the layer.templates[] array. Partials will be merged with the layer JSON instead of using Object.assign().

## Query

A query template can be referenced in parameterised requests to the [Query API](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#query).

Query templates protect against SQL injection since the template string itself is not sent from the client to the host. Complex queries maybe stored in a sql text file which the XYZ will cache as workspace templates.

The XYZ Host will import a script file as template.render() method if the module flag is set in the template entry.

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

# Locales

Locales define the functional and geographical extent of a mapview. A locale JSON object can be retrieved from the Workspace API and must be passed to the _mapp.Mapview_ decorator with the params argument. The default script will check whether any of the locale keys match mapp.plugins and provide the mapview as well as the key argument to the plugin method.

```js
"locales": {
 "UK": {
  "extent": {
   "north": 62,
   "east": 5,
   "south": 49,
   "west": -13,
   "mask": true
  },
  "idle": 0,
  "minZoom": 2,
  "maxZoom": 17,
  "gazetteer": {
   "provider": "GOOGLE",
   "country": "GB",
   "placeholder": "eg. London"
  },
  "plugins": [
   "${PLUGINS}/js/plugins/cluster_panel.js",
   "${PLUGINS}/js/plugins/styled_layer.js",
   "${PLUGINS}/js/plugins/measure_distance.js",
  ],
  "measure_distance": {
   "tooltip": "length",
   "units": "metric"
  },
  "locator": true,
  "layers": {}
```

## Layers

Layers defined in a locale are available to be requested as JSON object from the Workspace API. The JSON layer objects can passed to the _mapp.layer.decorate_ method and be added to a mapview thereafter.

```js
"layers": {
 "OSM": {
  "format": "tiles",
  "URI": "https://{a-c}.tile.openstreetmap.org/{z}/{x}/{y}.png",
  "attribution": {
   "© OpenStreetMap": "http://www.openstreetmap.org/copyright"
  },
  "group": "Base"
 },
```

The Workspace API will assign the layer object to a matching layer template if defined within the layer and loaded with the workspace.

```js
"retail_places": {
 "group": "Retail",
 "template": "uk_retail_places"
}
```

## Locations / infoj[]

Locations are defined as an infoj[] array of entries.

```js
"infoj": [
 {
  "type": "geometry",
  "display": true,
  "field": "geom_3857",
  "fieldfx": "ST_asGeoJSON(geom_3857)"
 },{
  "type": "pin",
  "field": "pin",
  "fieldfx": "ARRAY[ST_X(ST_PointOnSurface(geom_3857)),ST_Y(ST_PointOnSurface(geom_3857))]",
  "class": "display-none"
 },{
  "title": "ID",
  "field": "id",
  "inline": true
 }
]
```

### Entries

Infoj entries are JSON objects. The type key-value is used as reference for a [mapp.ui.locations.entries{}](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#entries) method to create an interface element for the Location View grid.