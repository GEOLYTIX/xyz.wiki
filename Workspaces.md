The JSON workspace defines which templates and locales are available to the XYZ host and Mapp library.

# DBS

A default `dbs` value can be defined in the workspace root. This will be the fallback if no other `dbs` has been defined either as request param, on a layer, or query template.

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

### Format

The format key value is used as reference to create an Openlayers source and layer when a JSON layer is [decorated](https://github.com/GEOLYTIX/xyz/wiki/MAPP#decoratelayer).

### Style{}

The layer style configuration defines how a layer will be styled in a mapview.

The **default** style is the core style assigned to any feature drawn in the mapview.

The **highlight** style will be assigned to the default style for any feature which is flagged as highlighted, e.g. by the [highlight()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#highlight) interaction.

The **cluster** style will be assigned to default style for any feature which has a count property to indicate the number of locations clustered in a single feature.

The **selected** style will be assigned to any feature which represents a location from the [mapviews.locations{}](https://github.com/GEOLYTIX/xyz/wiki/MAPP#locations) proxy.

The **label** entry configures feature labels to be rendered from a location field value.

A **theme** style will be assigned to the feature.style{} if a feature property defined by the theme's field matches the category key in a categorized theme or falls within the range of a graduated theme's `cat_array`.

The *layer.style.theme* will be assigned from the first entry in the **themes** object when a layer is decorated.

Setting the hideStylePanel flag in the layer JSON will prevent the [mapp.ui.layers.view()](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#view) method from rendering the style panel in the Location View.

```js
"hideStylePanel": true,
"style": {
  "default": {
    "fillOpacity": 0.2
  },
  "highlight": {
    "fillOpacity": 0.8
  },
  "cluster": {
    "clusterScale": 2
  },
  "selected": null,
  "label": {
    "display": true,
    "field": "rp_name",
    "overflow": true,
    "font": "16px sans-serif",
    "maxZoom": 18,
    "minZoom": 14,
    "title": "rp_name"
  },
  "themes": {
    "Retail Place type": {
      "type": "categorized",
      "field": "rp_type",
      "cat": {
        "City Centre": {
          "style": {
            "strokeColor": "#BA2D0B",
            "fillColor": "#BA2D0B"
          }
        },
        "Town Centre": {
          "style": {
            "strokeColor": "#F3A712",
            "fillColor": "#F3A712"
          }
        },
        "Urban Centre": {
          "style": {
            "strokeColor": "#FADF63",
            "fillColor": "#FADF63"
          }
        }
      }
    },
    "Simple": {
      "type": "basic"
    }
  }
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