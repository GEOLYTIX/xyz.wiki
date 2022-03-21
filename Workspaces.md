Workspaces define which templates and locales are accessible. Shared between the XYZ/MAPP, workspaces are used to configure Layers and Locations, grouped into Locales.

# Templates

Templates are required for queries and custom views to be accessible through the XYZ API. Locale layer configurations may be composed from shared layer templates.

Templates may be defined as a template value or loaded from a file src. The XYZ Workspace module will load all template values and methods from their defined sources and cache the values with the workspace object.

```js
"table_parameter_query": {
 "template": "SELECT * from ${table}",
 "dbs": "MAPP"
},
"embedded": {
 "src": "file:public/views/embedded.html"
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

## Locations

Locations are defined as an infoj array in the layer object.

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