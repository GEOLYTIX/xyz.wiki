The Configuration section of the XYZ Documentation is designed to provide a workspace configuration-oriented documentation for those configuring MAPP V4 instances. It is provided as a one-stop shop for configuration understanding, it will not go into detail on how specific methods are called. If you wish to understand more from a technical standpoint please refer to the other documentation provided.

# Workspace Set Up and Locales
All MAPP instances are required to have a ```workspace.json``` file, think of this as the central location in which you define which layers to display to the user, any additional functionality they may need and controlling access to locales based on roles. 
Please DO NOT use spaces in the locale names (use underscores instead). 
The workspace file in its simplest form will look like this (assuming you wish to provide two locales): 

```json
{
"locales": { 
    "locale_one": {}, 
    "locale_two": {} 
  }
}
```

# Locales

A locale is what we call a separate dropdown in the left-hand panel of the mapp view that allows you to swap to a different geographic extent or layer configuration - and can be controlled by roles. 

## Locale Set Up

### Locale Naming
Locales can be named using: 
``` json
 "locale_one": {
     "name": "Locale Name"
}
```
Here is where you provide a locale name that is used for display on the dropdown, and can have spaces in the string.

### Locale Roles
Each locale can have roles associated with it to control access to the locale as a whole. 
You can also control access to specific layers within a locale. 
``` json
"roles": {
	"role_name": null
}
```
### Gazetteer 
The Gazetteer is the location in which you search (the magnifying glass on the left-hand panel).

#### Google Gazetteer 
We can provide Google Search using: 
``` json
"gazetteer": {
  "Provider": "GOOGLE",
  "country": "GB",
  "placeholder": "e.g. London",
  "label": true,
  "streetview": true
}
```
* Country should refer to the Google two-letter country code
* Placeholder should be set to "e.g. CAPITAL CITY" (Unless instructed otherwise)
* Label should be set to true (this ensures when you search google appears as the tag, so you know where the search response is from)
* Streetview: true will provide the streetview window in the location panel when you click the searched location.

#### Client Data Gazetteer 
You can also provide a datasets array to the gazetteer object which will allow you to select fields that the user can search on from configurable layers within the instance. 
``` json 
"datasets": [
  {
    "layer": "layer_name",
    "table": "schema.table_name",
    "label": "id"
  }
]
```
* ```layer``` is the layer name used within the locale
* ```table``` is the table you wish to search within (this is necessary as a layer can have multiple tables associated with it)
* ```label``` is the field to search on. 
* By default this will search for your search term and a wildcard for anything following it ```search_term%```.
* To search for the search term anywhere in the field, add ```leading_wildcard: true```. This will search for ```%search_term%```.
* To alter the value displayed a fieldfx can be used e.g. ```concat(field_one, ',', field_two)```
* Adding ```leading_wildcard: true``` after an altered label allows searching on either term

### Geographic Extent 
```extent``` is used to provide the limits to the map window (so a user cannot pan beyond this extent).

``` json
"extent": {
	"north": 91,
	"east": 91,
	"south": 91,
	"west": 91
}
```

```view``` is used to provide the centre of the map view. 
* ```lat``` is the latitude.
* ```lng``` is the longitude.
* ```z``` is the zoom level to which you wish the map view to initially load at. 
```json 
"view": {
	"lat": 91,
  "lng": 91,
  "z": 15
}

```

```MinZoom``` is used to provide the minimum zoom a user can zoom to. 
``` json 
"minZoom": 5
```
```MaxZoom``` is used to provide the maximum zoom a user can zoom to. 
``` json
"maxZoom": 18
```

### Map Controls
* ```Locator: true``` will add the locator icon to the MAPP control panel.
* ```hide_layers: true ``` adds the hide layer plugin to the MAPP control panel.
* ```measure_distance``` allows the user to draw two points on the map window and return distance and time metrics between them from various providers.

### Measure Distance 
You can provide a range of configuration options for the Measure Distance. 
* In the ```tooltip```, you can alter the ```metrics```, ```units```, ```decimals```, ```suffix```.
* In the ```routes``` array, you can alter the ```provider```,```transportMode```, ```units```, ```convertTo```, ```decimals```, ```prefix```, ```suffix```, ```duration``` and ```style```.
``` json
  "measure_distance": {
        "tooltip": {
          "metric": "length",
          "units": "meter",
          "decimals": 0,
          "suffix": " mt"
        },
        "routes": [
          {
            "provider": "here",
            "units": "meter",
            "convertTo": "km",
            "decimals": 1,
            "suffix": " km",
            "prefix": "Driving ",
            "duration": "minutes",
            "style": {
              "color": "#ff3d00"
            }
          }
        ]
      }
```
## Templates
We must provide a templates array within the ```workspace.json``` file which contains the file paths and database connection we require for every layer used within the mapp instance. The ```dbs``` name comes from the ```DBS_connectionname```,  with the ```{TEMPLATES}``` from the ```SRC_TEMPLATES``` string in the client vercel-dev.json and vercel.json file in xyz_settings repository.

``` json
"templates": {
    "template_one": {
      "src": "${TEMPLATES}/folder/file/layer.json",
      "dbs": "NAME"
    },
```

## Workspace Layers 
Within each locale in the ```workspace.json``` file we must call each template that we wish to display to the user within that locale. 

```js
  "layers": {
        "osm": {
          "template":"template_one",
          //"name": "Template One",
          //"group": "Maps",
          //"display": true,
          // hidden: true,
          // roles: {
            //super: null
            // lite role cannot see this layer
          //},
          //"toggleLocationViewEdits": true,
        }
}
```

* ```template``` refers to the template inside the ```templates``` object you wish to call
* ```name``` (optional) allows you to set the name to display on the map left hand panel (This can be provided within the ```layer.json``` file itself too)
* ```group``` (optional) allows you to set the group you wish to put this layer within.
* ```display``` (optional) allow you to set the layer to be displayed automatically. The default is ```false```
* ```hidden``` (optional) allows you to hide the layer from the left hand panel (This can be useful if you want to display specific information in a report but not to the end user).
* ```roles``` (optional) allows you to specify the roles (from the user table) that are able to see this layer.
* ```toggleLocationViewEdits``` (optional) allows you to specify that editing can be toggled on and off for a location within that layer using the spanner icon.

# Layer Configuration
Here we are referring to the configuration you apply within a `layer.json` file, or into the `layers` section of the `workspace.json` file.

## Layer Types 

### MVT
MVT layers are typically used for polygon geometries, but can also be used for point geometries (remember NO clustering will occur so this is NOT suitable for large datasets).<br>We can also provide an mvt_cache here to speed up data load as the information can be cached.<br>IMPORTANT - If a layer has an mvt_cache please remember to TRUNCATE this table on the db after making any changes to the styling of the layer, as the style is stored in the cache.

``` json 
  "name": "Layer Name",
    "format": "mvt",
    "mvt_cache": "table_name_cache",
    "table":"table_name",
    "qID": "id",
    "geom": "geom_4326",
    "srid": "4326"
```
Here we can provide: 
* ```name```(optional) - The name displayed on MAPP, default will be the layer_key
* ```format``` - Which must be MVT
* ```mvt_cache```(optional)- The cache table for the information
* ```table``` - The table on the db holding the information for the layer
* ```qID``` - The unique identifier for each location in the table
* ```geom``` - The geometry to display on MAPP
* ```srid``` - The coordinate system of the layer

### WKT
WKT layers are typically used for point data, and are the <b>preferred point layer format</b>. Clustering can be controlled which means you can control the number of points shown on MAPP.
``` json 
  "name": "Layer Name",
    "format": "wkt",
    "table":"table_name",
    "qID": "id",
    "geom": "geom_4326",
    "srid": "4326",
    "cluster": {
       "distance": 10, 
       "label": "field" 
     }
```
Here we can provide: 
* ```name```(optional) - The name displayed on MAPP, default will be the layer_key
* ```format``` - Which must be `wkt`
* ```table``` - The table on the db holding the information for the layer
* ```qID``` - The unique identifier for each location in the table
* ```geom``` - The geometry to display on MAPP
* ```srid``` - The coordinate system of the layer
* `cluster` object which holds: 
* ```distance``` - This maximum distance in pixel between features to be aggregated as cluster. An increase in distance will mean that more points are aggregated.
* ```label``` - This is the field used for labelling when clicking on a cluster.


### Cluster
The Cluster format endpoint applies the cluster aggregation in the database to reduce the payload between server and browser. Every viewport change will require to re-load the data. The cluster format should only be chosen if the payload would otherwise exceed the capabilities of the WKT format. Cluster layer can be limited to certain zoom level if the query would otherwise exceed the capabilities of the database process. The dataset for cluster must be point type geometries from EPSG/SRID 3857, X and Y coordinates.

``` json 
"name": "Layer Name",
"format": "cluster",
"table":"table_name",
"geom": "geom_p_3857",
"cluster": {
  "resolution": 0.1,
  "label": "field", 
  "hexgrid": true,
  "fade": true
}
```
Here we can provide: 
* ```name```(optional) - The name displayed on MAPP, default will be the layer_key
* ```format``` - Which must be cluster
* ```table``` - The table on the db holding the information for the layer
* ```qID``` - The unique identifier for each location in the table. Required in order to get locations from the dataset.
* ```geom``` - The geometry to display on MAPP. Must be point type geometries.
* ```cluster.resolution``` - The resolution of the grid at zoom level to control the cluster aggregation. The default being 0.1. A higher value will increase the amount of clustering with fewer individual locations in the dataset response from the XYZ service.
* ```cluster.label``` - This is the field used for labelling when clicking on a cluster.
* `hexgrid` - This will cluster based upon a hexgrid, which can help with clusters being closed to geometry boundaris. But this may cause slowdown. 
* `fade` - This will fade in and out the clusters when you zoom in, which helps for the user experience. 

### GeoJSON
GeoJSON layers are able to handle both polygon and point geometries. <br>They are appropriate for use when you want to prevent clustering on a point layer with a larger dataset. 
``` json 
  "name": "Layer Name",
    "format": "geojson",
    "table":"table_name",
    "qID": "id",
    "geom": "geom_4326",
    "srid": "4326",
    "cluster": {
        "distance": 15,
        "label": "field"
    },
    "properties": {
        "field": "field"
    }
```
Here we can provide: 
* ```name```(optional) - The name displayed on MAPP, default will be the layer_key
* ```format``` - Which must be cluster
* ```table``` - The table on the db holding the information for the layer
* ```qID``` - The unique identifier for each location in the table
* ```geom``` - The geometry to display on MAPP
* ```srid``` - The coordinate system of the layer
* ```cluster``` - This controls the amount of clustering, with a higher value meaning more clusters, and a lower value meaning more points shown
* ```properties``` - This is an object in which you provide the fields used for styling the data. This much match the value provided in any style thematics.
* ```cluster_label``` - This is the field used for labelling when clicking on a cluster

## Initial Layer Configuration
At the beginning of the ```layer.json``` file we provide a few values: 
* ```name``` this is the name that will be displayed in the left-hand panel (this can also be provided in the layers array)
* ```meta```(optional) this will add a description to the layer
* `hover`(optional) this will allow you to provide the `field` or a custom JavaScript query for the `hover` interaction
* ```format``` this can be either ```mvt```, ```cluster``` or ```geojson```. 
* ```qID``` this is the unique identifier for the geometry, that will allow return of information in the left-hand panel just for that geometry
* ```geom``` this is the geometry to display on the map. This can be set to ```geoms``` if you wish the geometry to change with the zoom level 
* ```srid``` this is the projected coordination system of the layer. This is most probably ```4326``` or ```3857```
* ```mvt_cache``` for ```mvt``` layers only. This can be provided to cache the geometries on the map into a table. 
<br>This will help speed up the loading of a layer with lots of polygons to display
* ```table``` this is the table on the database to get the information from. This can be set to ```tables``` if you wish the table to change with the zoom level.

```js 
    "name": "Layer Name",
    "format": "mvt", // "format": "cluster", "format":"geojson"
    "qID": "id",
    "geom": "geom_3857",
    "srid": "3857",
    "table": "schema.table_name",
    //"mvt_cache": "schema.table_name__mvts",
    "hover": {
        "field": "field_name"
    },
    /* "geoms":
    {
        "10": null,
        "11": "geom_3857_25m",
        "12": "geom_3857"
    } */       
    //"mvt_cache": "xyz.x_mvts_uk_oa_acorn",
   /* "tables":
    {
        "10": null,
        "11": "schema.table_name"
    } */ 
```
## Layer Filters
We can apply filters to the layer when it is initially loaded. This allows us to filter out certain locations from the table from the db. 
This requires us to use the `current` object in the filter - so the configuration is slightly different to `infoj` filters. 

### Filter gte
A GTE (Greater Than or Equal To) Filter will include all locations that have a numeric value in that field of more than the defined numeric value. 
``` json 
"filter": {
            "current": {
              "field_name": {
                "gte": 10000
              }
            }
          }
```
### Filter lte
A LTE (Less Than or Equal To) Filter will include all locations that have a numeric value in that field of less than the defined numeric value. 
``` json 
"filter": {
            "current": {
              "field_name": {
                "lte": 10000
              }
            }
          }
```
### Filter in
An IN (In) Filter will include values in the information displayed in the layer. <br>This is useful as it will exclude all other values from the information displayed.
``` json 
"filter": {
            "current": {
              "field_name": {
                "in": [
                  "Include Me",
                  "Include Me Too"
                ]
              }
            }
          }
```
### Filter ni

An NI (Not In) Filter will exclude values from the information displayed in the layer. <br>This is useful if you have a long list of options and want to remove a few, rather than using a long Filter IN selection.
``` json 
"filter": {
            "current": {
              "field_name": {
                "ni": [
                  "Exclude Me",
                  "Exclude Me Too"
                ]
              }
            }
          }
```
### Filter like
A Like Filter will include values from the information displayed in the layer that are like the value defined. <br>This does not use an array, like IN or NI Filters do.
``` json 
"filter": {
            "current": {
              "field_name": {
                "like": "Include Me"
              }
            }
          }
```

## Infoj
The infoj is the term used to describe the information we provide in the left-hand panel of the map window when you click on a geometry. This is an array of objects that make up what the user wishes to see. 

### Basic Set Up
The infoj should be set up with all fields and a title given to each infoj object. 
There are a range of customisation options you can provide, however the minimum is a title and the field from the table.

```json 
{
  "field": "id",
  "title": "ID"
}
```

### Field Types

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

#### Isoline HERE
```type:isoline_here``` will call the HERE API to generate drivetime or walktime catchments around a point geometry, and store them to the db in the ```field``` provided.
* ```label``` will provide a checkbox to toggle display of the catchment. 
* ```fieldfx``` must be provided as ```ST_asGeoJSON(field_name)```.
* ```params``` must be provided to call the API, ```minutes``` for the catchment size, and ```transportMode``` which can be either ```pedestrian``` or ```vehicle```.

``` json 
{
  "label": "Label",
  "field": "field_name",
  "fieldfx": "ST_asGeoJson(field_name)",
  "type": "isoline_here",
  "params": {
      "minutes": 10,
      "transportMode": "pedestrian"
  },
  "style":{
      "strokeColor": "#f4511e",
      "fillColor": "#fff",
      "strokeWidth": 3,
      "fillOpacity": 0
  }
}
```
#### Isoline Graphhopper
```type:isoline_graphhopper``` will call the Geolytix Drivetime API to generate drivetime catchments around a point geometry, and store them to the db in the ```field``` provided.
* ```label``` will provide a checkbox to toggle display of the catchment. 
* ```fieldfx``` must be provided as ```ST_asGeoJSON(field_name)```.
* ```params``` must be provided to call the API, ```minutes``` for the catchment size.
``` json 
{
  "label": "Label",
  "field": "field_name",
  "fieldfx": "ST_asGeoJson(field_name)",
  "type": "isoline_graphhopper",
  "params": {
      "minutes": 10,
  },
  "style":{
      "strokeColor": "#f4511e",
      "fillColor": "#fff",
      "strokeWidth": 3,
      "fillOpacity": 0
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

### Inline
You can display infoj fields as inline using ```inline: true```, which means they will display in a 2x1 grid on the row in the infoj, with the title and field information on the same row. 
If you do not provide ```inline: true``` it will be set to ```false``` (default) which means they will display underneath the infoj field title. 

### Fieldfx
* Fieldfx allows you to alter the value displayed in the infoj. 
* This is particularly useful if you wish to apply formatting to a number, convert values or change the field ``` "ROUND(numeric_value,2)" ```
* This can be provided as an SQL query, but must all be provided on a single line.
* If you wish to provide an SQL query, you must ensure the ```WHERE``` clause includes ```WHERE id= $1```.
* ``` SELECT ROUND(numeric_value2,2) FROM table_2 LEFT JOIN table_1 ON t1.id = t2.id WHERE id=$1```

### Suffix
Suffix allows you to add a suffix to the end of the field value in the infoj. This is useful if you are displaying percentages.
```suffix: '%' ```

### Prefix
Prefix allows you to add a prefix to the start of the field value in the infoj. This is useful if you are displaying currencies.
```prefix: '£' ```

### Groups
You can put infoj objects into a group to help break up the information. 
* You must provide a group name to do this, which will be displayed above the first infoj object with that group associated to it.
* On one of the infoj objects with that group, you can provide ```expanded: true```. 
<br>This will set the group to be expanded automatically, so you can see each entry. 
<br> By default it will be collapsed.
``` js
group: 'Group Name'
// expanded: true
```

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


### Filter Types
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
### ObjectAssignFromField
* This allows you to use a query to build a json_object that can then be passed into an object in the ```infoj```.
* This is particularly useful if you wish to define the title using values that may change (ie you wish to display the year from a year field that can be updated). 
* Here, you first create an ```infoj``` object to define the title, and set it to display-none (so the user cannot see). This ```infoj``` object will have a fieldfx to create the json object.
* Then, you create a second ```infoj``` object for the field value (perhaps a count for a year), and assign the objectAssignFromField to this.
* This will then assign your title object to the ```infoj``` object.
* If you wish to use the field from this within a filter you will need to provide a label for the filter within the filter block. 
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

## Editing
Editing is possible on locations, so the user could for instance alter a field name, add a comment or move a geometry and this would be stored to the database.
<br>We have two controls for editing available: 
* If you set ```edit:true``` on fields in a ```layer.json``` file, then by default editing will be toggled on with no way to toggle it off.
* Adding ```toggleLocationViewEdits: true``` will add a spanner to the location entry that can be toggled for editing. This can be placed either in the ```workspace.json``` file or directly within the ```layer.json``` file. 
<br> This is particularly useful if any of your fields use formatting or ```fieldfx```.
<br> This should be used as the default as it is much neater for the user.

### Location Editing 
#### Adding New Locations
Within the ```layer.json``` file adding an `draw` object at the top of the file will allow you to apply editing on the location. 
<br>This means that you can allow users to add new geometries. 
```json 
"draw": {
    "polygon": {},
    "circle": {
        "radiusMax": 10000,
    },
    "circle_2pt": {
        "tooltip": {
            "metric": "distance"
        }
    },
    "rectangle": {},
    "line": true,
    "point": true
}
```

* `polygon' - This allows the user to draw a new polygon onto the layer and save it to the database.
* 'circle` - This allows the user to draw a new circle onto the layer and save it to the database. <br>You can provide a maximum radius allowed here.
* `circle_2pt` - This allows the user to draw a circle by clicking two points, with a tooltip of the size of the circle, and save it to the database. 
* `rectangle` - This allows the user to draw a rectangle and save it to the database. 
* 'line' - This allows the user to draw a line and save it to the database.
* 'point' - This allows the user to draw a point and save it to the database. 

##### Optional Draw Method Parameters
* `label`- You can provide a label to all of the `draw` methods to specify the label that will be used for the button instead of the default. 
``` json 
"draw": {
    "polygon": {
        "label":"Add New Polygon"
    }
}
```
* `defaults`- You can provide the `defaults` object to all of the `draw` methods to specify a field or fields on the database that should be updated when a new location is added of that type. <br>A use case for this would be a Catchment Statistics layer that allowed the user to draw circles, polygons or rectangles - and you wish to theme on the type of geometry added. 
``` json
"draw": {
    "polygon": {
        "defaults": {
            "field": "polygon"
        }
    },
    "circle": {
        "defaults": {
            "field": "circle"
        }
    }
}
```

#### Deleting Locations
* To delete locations, we must provide `deleteLocations: true` to the layer. 
* This will add a bin icon to the location toolbar when added selected. 
* Allowing you to remove the geometry. 

### Location Info Editing 
It is also possible to edit field values within a location, and save these to the database. 
<br>To do this, within the `infoj` object for that particular field, we add `edit: true`. 
<br>This will allow the user to edit, and when they finished if the press the cloud icon then changes will be stored into the database.

``` json 
  "infoj": [
    {
      "field": "field_name",
      "title": "Field Name",
      "inline": true,
      "edit": true
    }
  ]
```
#### Modifying Geometry
* If you wish to edit geometry, then we must specify this in the `edit` object. 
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
### Dependents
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

## Layer Dataview
A Layer Dataview (chart or table) is linked to a particular layer. Here the query used to create the dataview would likely select all rows from the table associated with the layer.

These Layer Dataviews are created within the `dataviews` object in the `layer.json` file.

### Table Dataview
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

### Chart Dataview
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

## Style
The style object allows us to provide thematics, geometry styling and labelling to the map geometry.

### Default 
A default styling can be provided which will be used if a geometry does not meet the criteria for any thematic.
``` json
 "default": {
            "fillColor": "#d9d9d9",
            "fillOpacity": 0.5,
            "strokeWidth": 0.01,
            "strokeColor":"#d9d9d9"
        }
```

### Highlight
A highlight styling can be provided which is used when you hover over a geometry. This is useful to let the client know which geometry they are selecting. 

For polygons we recommend using a ```fillColor``` and ```strokeWidth```
``` json  
 "highlight": {
            "fillColor": "#DBD56E",
            "strokeColor": "#000",
            "strokeWidth":1,
            "fillOpacity": 0.7
        }
```

For points we recommend using a ```scale```
``` json  
    "highlight": {
            "scale": 1.3
        }
```

### Cluster
This is relevant only for ```cluster``` layers. You can provide a cluster style that is used when clustering points on the map.<br>If the default styling is an SVG and the cluster as a non-SVG, make sure to add ```svg: null``` to the ```cluster``` object to allow this.<br>You can provide `clusterScale: null` if you wish for the cluster to be a single size, and not resize based on how many points are within it. 
``` json
"cluster": {
            "fillColor": "#0090C1",
            "clusterScale": 0.8
}
```
### Template Lookup for Fieldfx Equivalent 
Within the style object we can also use a `template` lookup from the `workspace.json` to do the equivalent of a `fieldfx`.
This is configured using `field: template_name`. Where `template_name` exists as in the `workspace.json`.
This allows us to select a different field, round a field or perhaps ensure that null values are set to 0 as `fieldfx:"coalesce(field_name,0)"`

### Style Types
There is a range of types we can provide to ```cluster``` layers, that will alter the shape displayed on the map.

#### Target
* ```type: target``` - This will draw a circle onto the map.

#### Diamond
* ```type: diamond``` - This will draw a diamond onto the map.

#### Dot
* ```type: dot``` - This will draw a dot onto the map.

#### SVG
* ```type: svg``` - This will allow you to draw an svg onto the map. 
```  json 
    "style": {
              "svg": "https://geolytix.github.io/MapIcons/brands_2023/brands/brand.svg"
            }
```
* You can also stack multiple SVG icons, so you can provide a background and foreground SVG. 
```  json 
    "style": {
              "icon": [
                {
                  "svg": "https://geolytix.github.io/MapIcons/background.svg"
                },
                {
                  "svg": "https://geolytix.github.io/MapIcons/foreground.svg"
                }
              ]
            }
```

#### Template
* This requires a `svg_templates` object in the `workspace.json` file, that contains the URL and a key to the SVG you wish to use. 
``` json
 "svg_templates": {
        "template_pin": "https://geolytix.github.io/MapIcons/pins/pink_master_pin.svg"
      }
```
* ```type: template``` - This will allow you to substitute the properties of an SVG defined in the ```svg_templates``` section of the ```workspace.json``` file.
``` json 
     "style": {
              "type": "template",
              "template": "pin",
              "substitute": {
                "#FF69B4": "#006BFF"
              }
            }
```
Here we provide: 
* ```type: template``` 
* ```"template": "pin"``` - Which will point at the pin entry in the ```svg_templates``` section of the ```workspace.json``` 
* ```"substitute"``` - Which we say the hex colour we want to substitute, and then what we want to change it to. <br> This is useful as it allows us to have one SVG that can be edited in the configuration. 

### Labels
You can provide a label for geometries on a layer, which is accessed via the checkbox in the style panel.
``` jsonc 
   "label": {
            "field": "field_name", // "field": "concat(field_name, field_type)"
            "template": "stores_label", // needs to be in workspace file
            "title": "Toggle Label Display",
            "overflow": true,
            "display": true,
            "count": true,
            "fillColor": "#ee4b2b",
            "strokeColor": "#fff",
            "strokeWidth": 3,
            "minZoom": 9,
            "maxZoom": 15,
            "offsetX": -10,
            "offsetY": 10
        },
```

* ```field: 'field_name'``` will provide a single field as the label. 
* ```display: true``` will set the label to display automatically. 
* ```title``` will provide the label displayed on the checkbox, if not provided then the default is 'Display labels'.
* ```overflow: true``` for use on ```format: mvt``` layers, this will allow labels to expand beyond the polygon boundaries. 
* ```minZoom``` will provide the minimum zoom of the map required to display labels.
* ```maxZoom``` will provide the maximum zoom of the map required to display labels.
* ```count: true``` for use on ```format: cluster``` layers, this will add a count of the points within a cluster as the label.
* ```fillColor``` will provide the label colour.
* ```strokeColor``` will provide the label highlight colour.
* ```strokeWidth``` will provide the stroke highlight width around the label.
* ```offsetY``` will move the label on the Y axis. <br>A negative value will move the label up from the centre of the geometry. <br>A positive value will move the label down from the centre of the geometry.
* ```offsetX``` will move the label on the X axis. <br>A negative value will move the label left from the centre of the geometry. <br>A positive value will move the label right from the centre of the geometry.

#### MVT Layers Labels
* You can provide an SQL query directly to the `field`, such as `"field": "concat(field_name, field_type)"`. 
* You CANNOT use `template` - so you must provide the SQL query using the `field` key. 

#### Cluster and Geojson Layers Labels
* You CANNOT provide an SQL query directly to the `field`, and instead need to use a `template` if you wish to display multiple fields or change the displayed fields. 
* This `template` should be provided in the `templates` section of the `workspace.json` file, e.g. `"template": "concat(field_name, field_type)"`.

### Themes
The themes object allows us to provide a list of thematics to style on. 
Theme types available for use: 
* ```type: categorized``` - For categoric (text) breaks in the data
* ```type: graduated``` - For graduated (numeric) breaks in the data
* ```type: distributed``` - For styling neighbouring geometries in different colours
* ```type: split_variable_theme``` - For styling based on N variables within the data, with each variable providing a different thematic icon.

#### Meta Tag 
Within each thematic option we can provide a ````meta: "Text to Display"````. <br> This will provide a description to the user of the thematic style, and allows extra information to be given. 
``` json 
  "themes": {
              "Retail - Simple": {
                "type": "categorized",
                "meta": "Text to Display",
                "field": "retailer",
                "cat": {
                  "A": {
                    "style": {
                      "svg": null,
                      "type": "target",
                      "fillColor": "#ffbf45",
                      "layers": {
                        "0.875": "#fa6f08",
                        "0.75": "#ef3c11",
                        "0.625": "#001f79",
                        "0.5": "#02bee3",
                        "0.25": "ffffff"
                      }
                    }
                  }
                }
              }
            }
```

#### Categorized Themes
Categorized themes are used for categoric data, often this will be a list of distinct text values from a field on the database. 
``` json
"themes": {
            "Theme Name": {
                "type": "categorized",
                "field": "field_name",
                "cat": {
                    "Text 1": {
                        "style": {
                            "fillColor": "#8dd3c7"
                        }
                    },
                    "Text 2": {
                        "style": {
                            "fillColor": "#ffffb3"
                        }
                    },
  "Text 2": {
                        "style": {
                            "fillColor": "#ffffb3"
                        }
                    },
                     "Text 2%20%26%203": {
                        "label": "Text 2 & 3",
                        "style": {
                            "fillColor": "#ffffb3"
                        }
                    }
                }
            }
        }
```
Here we provide: 
* ```Theme Name``` which is what will be displayed to the user in the thematic dropdown on MAPP.
* ```field: 'field_name'``` which is the field we wish to theme on.
* ```cat``` which is an object of distinct categoric themes. 
* Within ```cat``` we provide distinct categoric themes, and a ```style``` for each. This can include ```fillColor```,```fillOpacity```,```strokeColor```, ```strokeWidth``` and a ```label```. 

Please remember categoric values CANNOT have `&` within them, however we can replace this with `%26` and then use a label to display the `&`.
<br>If the categoric values contains ' & ', this must be fully encoded using `%20` for spaces, and `%26` for the `&`. 
<br>So, 'Hello & Goodbye' would need to 'Hello%20%26%20Goodbye'.
<br> For encoding values for all special characters see [here](https://www.w3schools.com/tags/ref_urlencode.ASP).

#### Graduated Themes
Graduated themes are used for numeric data, where we provide the numeric breaks for the thematic.
``` json
 "themes": {
      "Theme Name": {
        "type": "graduated",
        "field": "field_name",
        "cat_arr": [
          {
            "value": 0,
            "label": "0 to 8k",
            "style": {
              "fillColor": "#053061",
              "fillOpacity": 0.5
            }
          },
          {
            "value": 8000,
            "label": "8 to 15k",
            "style": {
              "fillColor": "#2166ac",
              "fillOpacity": 0.5
            }
          }
        ]
      }
    }
```
Here we provide: 
* ```Theme Name``` which is what will be displayed to the user in the thematic dropdown on MAPP.
* ```field:'field_name'``` which is the field we wish to theme on.
* ```cat_arr``` which is an array of ```value```, ```label``` and a ```style``` for each break.
* Within ```cat_arr``` we provide values for breaks, and a ```style``` for each. This can include ```fillColor```,```fillOpacity```,```strokeColor```, ```strokeWidth``` and a ```label```. 

#### Distributed Themes
A distributed theme allows us to ensure that neighbouring geometries are displayed in different colours to the user. 
``` json
	"themes": {
			"Theme Name": {
				"type": "distributed",
				"field": "field_name",
				"cat_arr": [
					{
						"fillColor": "#E57373"
					},
					{
						"fillColor": "#AB47BC"
					},
					{
						"fillColor": "#5C6BC0"
					},
					{
						"fillColor": "#29B6F6"
					}
				]
			}
           }
```
Here we provide: 
* ```Theme Name``` which is what will be displayed to the user in the thematic dropdown on MAPP.
* ```field:'field_name'``` which is the field we wish to theme on (this doesn't actually do anything here as it uses the geometries instead of a field).
* ```cat_arr``` which is an array of ```style``` for each geometry.
* Within ```cat_arr``` we provide a ```style``` for each. This can include ```fillColor```,```fillOpacity```,```strokeColor```, ```strokeWidth```. 

#### Split Variable Themes
A split variable theme allows us to use any number of fields concatenated together to create a thematic icon for each. 
<br> So if we had two fields, brand and stage, we can have icons for all the brands, and icons for all the stages within this theme, displayed together on the map.

IMPORTANT - To use this theme type we have to provide ````"${PLUGINS}/plugins/split_variable_theme.js"```` in the ````plugins```` section of the ````workspace.json```` file.

``` json
	"themes": {
      "Development Stage": {
        "type": "split_variable_theme",
        "reverse": true,
        "field": "field_name",
        "cat_template": "cat_template",
        "aggregate": "array_agg",
        "cat": {
          "Brand One": {
            "filterField":"brand",
            "style": {
              "svg": "https://geolytix.github.io/MapIcons/brands_2023/brands/brand.svg",
              "backgroundLegendIcon": {
                "type":"square",
                "fillColor": "#7d7675"
              }
            }
          },
          "Brand Two": {
            "style": {
              "svg": "https://geolytix.github.io/MapIcons/brands_2023/brands/brand_white.svg",
              "svgLegend": "https://geolytix.github.io/MapIcons/brands_2023/brands/brand_black.svg",
          },
```
Here we can provide: 
* ```Theme Name``` which is what will be displayed to the user in the thematic dropdown on MAPP.
* ````field:'field_name'```` which is the field we wish to theme on (this doesn't actually do anything here as it uses the cat_template instead of a field).
* ````cat_template: 'cat_template'```` which is a template in the ````workspace.json```` file that concatenates all the fields needed together. <br> 
Example: ````  "cat_template": {
      "template": "CONCAT(field_one, '|', field_two)"
    }````.
* ````aggregate: array_agg```` which must be provided to aggregate the themes.
* ````cat```` which is an array of ````style```` for each category in the N fields used in the ````cat_template````.
* ````reverse:true```` which will swap the style config around - so if you put stage at the bottom and brand at the top of the configuration, but wished for them to be drawn with stage behind the brand logo, then reverse:true reorders them. 
* ````filterField: field_name```` providing the field_name in which that particular thematic style option comes from. <br>This will then allow the user to filter out that thematic style option by clicking on the label of the style. <br> This will then disable that thematic style option by greying it out and removing it from display on the map.

Within the ````style```` for this thematic we have multiple options:
* We can provide just an ````svg```` or a ````type:target```` as we normally would. 
* We can also provide ````svgLegend```` which allows us to assign a different ````svg```` to the legend than is displayed on the map. <br> This is useful if the SVG is all white on the white legend, so we can provide a black icon here instead. 
* We can also provide ````backgroundLegendIcon```` which allows us to assign a background behind the ````svg```` in the legend. <br> ````backgroundLegendIcon```` allows a few parameters: 
* ````type: square```` or ````type: circle```` for the shape of the background image. 
* ````type: square```` allows you to provide ````fillColor```` to the shape. 
* ````type: circle```` allows you to provide ````fillColor````, ````strokeColor````, ````strokeWidth```` to the shape.


## Plugins
Plugins are additional functionality we can provide to MAPP to produce different outputs.
<br>'Core' plugins are those that we deem useful for multiple instances, so provide them in a central location. 
<br>Custom plugins will be context-specific and should live in client directory.
<br>All 'core' plugins will live within this repository https://geolytix.github.io/mapp/plugins/ - and a list of plugins, their configuration and functionality will be provided here.
<br>
### Plugin Types
There are 3 main types of plugins: 
* Mapview Plugins - these plugins work on the initial load of MAPP (for example adding a new button to the button drawer on the main MAPP display).<br>They can be signified by the reference to mapview in the parameters of the plugin.
``` js
 mapp.plugins.plugin_name= (options, mapview) => {}
```
* Layer Plugins - these plugins work on a layer on MAPP (for example adding an icon scale slider to the layer panel on MAPP).
<br>They can be signified by the reference to entry in the parameters of the plugin.
``` js
  mapp.ui.layers.panels.plugin_name= (layer) => {}
```
* Entry Plugins - thse plugins work on individual location entries, so when you click on a location and open up the infoj (for example adding a 'Run Model' button to an entry).
<br>They can be signified by the reference to entry in the parameters of the plugin.
``` js
 mapp.ui.locations.entries.plugin_name= (entry) => {}
```
### How to Call Plugins
The ```plugins``` array is used to provide an array of core or custom plugins to the locale.
<br>This must be provided inside the ```workspace.json``` file within every locale you are creating.
* Core plugins are provided using ``` “${DIR}/js/plugins/plugin_name.js” ```
* Custom plugins are provided using ``` “${PLUGINS}/folder/plugins_folder/plugin_name.js” ```

#### Mapview Plugins
Mapview plugins are called directly within the locale of that instance. These may require parameters to be provided too, or may just need an empty object. 
``` json 
   "plugin_name": {
        "title": "Plugin"
      }
```

#### Layer Plugins
Layer plugins are called within the layer object within the locale of that instance. These may require parameters to be provided too, or may just need an empty object. 
``` json
 "icon_scaling": {}
```
The example provided above generates a panel on the layer for scaling the icons shown on MAPP.

#### Entry Plugins
Entry plugins are called within the ```layer.json``` file within the ```infoj```. Entry plugins are called using the ```type``` key, with the value being set as the name of the plugin. Any parameters can also be provided here.
``` json
 {
          "group": "Infoj Group",
          "type": "plugin_name"
 }
```

## Reports
This section will outline how we go about creating custom views (reports) using the XYZ Framework. 

### Initial Set Up 
#### Create HTML File
* The first stage of the set-up is to create a `html` file that we will populate 
``` js 
<!DOCTYPE html>
<html lang="{{language}}">

<head data-dir="{{dir}}" data-user="{{user}}" data-login="{{login}}" data-locale="{{locale}}">
  <title>Site Assessment Report</title>

  <link rel="icon" type="image/x-icon" href="{{dir}}/public/icons/favicon.ico" />

  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- The OL library is required for any map and should not be imported dynamically. -->
  <script src="https://cdn.jsdelivr.net/npm/ol@v7.3.0/dist/ol.js" defer></script>

  <!-- The mapp library is required for the map control. -->
  <link rel="stylesheet" href="{{dir}}/public/css/mapp.css" />
  <script type="module" src="{{dir}}/public/js/lib/mapp.js" defer></script>

  <!-- This report will use charts;
    Dynamic import will be skipped if the chart library is already assigned to the window. -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <!-- The mapp.ui library is required from interface elements such as data and location views. -->
  <link rel="stylesheet" href="{{dir}}/public/css/ui.css" />
  <script type="module" src="{{dir}}/public/js/lib/ui.js" defer></script>

  <!-- Custom CSS will be added here to design the Report Layout -->
  <style></style>
  <!-- Custom HTML will be added here to set up the Report Layout -->

<body>
</body>
<!-- Custom JS will be added here to add elements into the divs defined in the body -->
<script>
  window.onload = async () => { };
</script>
</head>
</html>
```
#### Add HTML file link to Workspace
* Add this to the `workspace.json` in the `templates` section. 
``` json 
"site_report": {
      "src": "${TEMPLATES}/folder/report.html"
    }
```
#### Add type:report to layer
* Then call it in the `infoj` of the `layer.json` file. 
``` json 
  {
      "type": "report",
      "report": {
        "label": "Report",
        "template": "site_report"
      }
    },
```
### Commonly Used CSS / HTML

#### Map Class

#### CSS Code

```css
.map {
      height: 100%; /* Needs a height to display */
      min-height: 25vh; /* Ensures a minimum height */
      width: 100%; /* Needs a width to display */
      position: relative; /* Ensures elements can use it for absolute positioning */
    }

```

#### Creating a header with SVG's on either side of a Title with a date beneath.

#### CSS Code

```css
.header {
    height: 40px; /* Sets the height of the header element to 40 pixels */
    display: flex; /* Displays the elements within the header as a flex container */
    align-items: center; /* Vertically aligns the elements within the header */
    justify-content: space-between; /* Distributes the elements evenly along the horizontal axis */
    padding: 0 10px; /* Adds 0 pixels of padding on the top and bottom, and 10 pixels of padding on the left and right */
}

.page {
      width: 210mm; /* Sets dimensions for a4 page */
      height: 297mm; /* Sets dimensions for a4 page */
      margin: 5mm auto; /* Sets dimensions for a4 page */
      padding: 5mm; /* Sets dimensions for a4 page */
      page-break-after: auto; /* Sets dimensions for a4 page */
      box-shadow: 1px 1px 5px #999; /* Gives a shadow effect for the page */
      display: flex; /* Displays the elements within the title-container as a flex container */
      flex-direction: column; /* Arranges the elements vertically within the title-container */
      gap: 3mm; /* Sets dimensions for a4 page */
    }

.title-container {
    display: flex; /* Displays the elements within the title-container as a flex container */
    justify-content: center; /* Horizontally centers the elements within the title-container */
    align-items: flex-start; /* Aligns the elements to the top within the title-container */
    flex-direction: column; /* Arranges the elements vertically within the title-container */
    margin-bottom: 5px; /* Adds 5 pixels of margin at the bottom of the title-container */
}

    .container {
      display: flex; /* Displays the elements within the title-container as a flex container */
      justify-content: center; /* Horizontally centers the elements within the title-container */
      align-items: flex-start; /* Aligns the elements to the top within the title-container */
      gap: 10px; /* Applies a gap around the container */
    }

    .container>* {
      width: 50%; /* Items inside the container side by side take up half the page */
    }

    .container1-3 {
      width: 40%; /* Change the width of the item to 40% */
    }

    .container2-3 {
      width: 60%; /* Change the width of the item to 60% */
    }

h1 {
    font-size: 2em; /* Sets the font size of h1 to 2em (equivalent to 32 pixels) */
    font-weight: 600; /* Sets the font weight of h1 to 600 (bold) */
    align-self: center; /* Horizontally centers the h1 element within its container */
}

.svg1,
.svg2 {
    max-height: 40px; /* Sets the maximum height of svg1 and svg2 to 40 pixels */
    width: auto; /* Allows the width of the svg elements to adjust automatically */
}

.svg1 {
    margin-right: 10px; /* Adds 10 pixels of margin on the right side of svg1 */
}

.svg2 {
    margin-left: 10px; /* Adds 10 pixels of margin on the left side of svg2 */
}

@media print { /*Media queries for print to pdf */
      @page {
        size: A4 portrait;
        margin: 0;
      }

      .page {
        margin: 0;
        box-shadow: none;
      }

      #backspacer {
        display: none;
      }
    }

```

#### HTML Code

```html

<header>
    <img class="svg1" viewBox="0 0 40 40" src="brand1.svg"></img>
    <div class="title-container">
        <h1>TITLE</h1>
        <span class="date" style="align-self: center;"></span>
    </div>
    <img class="svg2" viewBox="0 0 40 40" src="brand2.svg"></img>
</header>

```

#### Creating a subheader with a background and box shadow

#### CSS Code

```css
        .subheader {
            padding: 10px;
            text-align: left;
            background: #000; /* Replace with hex code of choice */
            color: white;
            font-size: 15px;
            margin-bottom: 5px;
            box-shadow: 1px 1px 5px #999; /* Adds a slight shadow to the box */
        }

```

#### Overwriting Tabulator Colours

#### CSS Code

```css

/* Overrides the background color of the column groups in the Tabulator component */
.tabulator [role="columngroup"] {
    background-color: #000 !important; /* Replace with hex code of choice */
}

/* Overrides the background color of the column headers in the Tabulator component */
.tabulator [role="columnheader"] {
    background-color: #000 !important; /* Replace with hex code of choice */
}

/* Overrides the color of the column titles in the Tabulator component */
.tabulator-header .tabulator-col .tabulator-col-title {
    color: #fff; /* Replace with hex code of choice */
}

/* end tabulator overrides */


```



### Initial JavaScript Set Up
``` js 
 /////////////////////// INITIAL SET UP  ///////////////////////

      // The view endpoint will assign the url path as dir parameter.
      const host = document.head.dataset.dir;

      // Assign the current date to the page header.
      document.querySelectorAll(".date").forEach(
        (element) =>
          (element.textContent = new Date().toLocaleDateString("en-EN", {
            year: "numeric",
            month: "short",
            day: "numeric",
          }))
      );

      // Should be hardcoded if known which locale is used.
      const locale = await mapp.utils.xhr(
        `${host}/api/workspace/locale?locale=UK`
      );
      // load locale from hook.
      //.xhr(`${host}/api/workspace/locale?locale=${mapp.hook.current.locale}`);

      await mapp.utils.loadPlugins([locale.plugins[0]]);

      // Execute plugins
      Object.keys(locale).forEach((key) => {
        mapp.plugins[key] && mapp.plugins[key](locale[key], null);
      });

      // Load selected layers. Use locale.layers to load all.
      const layers = await mapp.utils.promiseAll(
        [
          "layer_name_one",
          "layer_name_two",
          "layer_name_three",
          "sites"
        ].map((layer) =>
          mapp.utils.xhr(
            `${host}/api/workspace/layer?` +
              `locale=${locale.key}&layer=${layer}`
          )
        )
      );

      // Create the sites layer as a hidden layer
      hiddenLayersSites = new Set(["sites"]);
```

### Getting the Location and Create Mapviews
*  To create a new Map in a report, you need to define the `target` which is a named div element in the html file body.
* Then you need to add layers to this using `.addLayer` on the name of that map object, adding the name of all layers you wish to display on that map into the `new Set([])`. 
* By default, the `sites` layer (this should be the layer the report is generated from), is set to display false. 
* Then, we select the particular ID of the location (equivalent to clicking on it in the central MAPP window).
* Then, we assign the new map created to the location we have just selected.

``` js 
  // Create mapview.
      const locationMap = mapp.Mapview({
        host: host,
        target: "location-map",
        locale: locale,
        scalebar: "metric",
        scrollWheelZoom: true,
      });

      // Filter layers array and add layers for display
      await locationMap.addLayer(
        layers
          .filter((layer) =>
            new Set(["mapbox_base", "mapbox_label", "sites"]).has(layer.key)
          )
          .map((layer) => {
            layer.display = !hiddenLayersSites.has(layer.key);
            return layer;
          })
      );

      // Get store location
      const location = await mapp.location.get({
        layer: locationMap.layers["sites"],
        id: mapp.hooks.current.id,
      });

      // Assign mapview and layer to location.
      location.layer = locationMap.layers["sites"];

```

#### Altering the zoom at which layers display for the report (Tables)

``` js 

        // Get the layer
        const exampleLayer = layers.find(
            (layer) => layer.key === "example_layer"
        );

        // Set the new layer zoom by providing a table for the query response
        exampleLayer.tables = {
            6: null,
            7: "schema_name.example_table"
        };

```

### Selecting Infoj Elements to Show
* This section will first remove editable ability from `infoj` elements, as the Report should be a summary and not editable. 
* Then, we create an array by filtering from the `infoj` all the entries we wish to display in the report using their field value to do so inside a `new Set([])`.
* (optional) - We can then remove the group from the `infoj` elements, which will remove the Group Dropdown from display.
* Then, we append this into a named div from the HTML file, in this case `location-info`. 
``` js 
  // Remove editable fields in report.
      location.infoj.forEach((entry) => delete entry.edit);

      // Create an array of filtered entries for the location view
      const locationInfoArray = location.infoj.filter((entry) =>
        new Set([
          "field_one",
          "field_two"
        ]).has(entry.field)
      );

      // Remove groups from filtered entries
      locationInfoArray.forEach((entry) => delete entry.group);

      // Create and append location info.
      document
        .getElementById("location-info")
        .append(mapp.ui.locations.infoj(location, locationInfoArray));
```

### Zooming to the Location 
* It is possible to set the Zoom Level of the Report and centre on the location. 
* set the zoom to 10 using `setZoom()`; 
* Centre to the location pin, which needs to be in the projection `EPSG:3857`, so this example is transformed from `EPSG:4326`. 

``` js 
      // Set zoom...
      locationMap.Map.getView().setZoom(10);

      // and centre from location pin.
      locationMap.Map.getView().setCenter(
        ol.proj.transform(
          location.infoj.find((entry) => entry.field === "pin").value,
          "EPSG:4326",
          "EPSG:3857"
        )
      );
```
### Adding Geometries
* It is possible to add geometries from the `infoj` to the Maps on the Report. 
* First, select the geometries from the `infoj` using `new Set([])` and filtering on the field value in the `infoj`.
* Then, we draw them to the map. 
* Then, we use `flyTo()` to fly to the extent of the geometries. 

``` js 
 // Filter geometry entries from location.
      let locationGeometryEntries = location.infoj.filter((entry) =>
        new Set(["pin", "isoline_5min", "isoline_10min", "isoline_15min"]).has(
          entry.field
        )
 );

 // Draw geometries to map.
    mapp.ui.locations.infoj(location, locationGeometryEntries );

 // Fly to extent of the draw location geometries.
    location.flyTo();
```
### Adding Geometries as Layers
* It is possible to add `infoj` geometry elements to the maps in a Report. 
* This is very useful as it allows the geometries to be shown in a legend, and also allows layer toggles to include geometries from that sites `infoj`.

``` js 
   // Grab the selected catchment from the location.
      const selectedCatchmentChoice = location.infoj.find(
        (entry) => entry.field === "comparison_isochrone"
      );

      // Lookup the selected catchment against the infoj field name
      selectedCatchmentLookup = {
        "Geom_1": {
          geom: "geom_1",
          type: "Geom_1",
        },
        "Geom_2": {
          geom: "geom_2",
          type: "Geom_1",
        },
      };

      // Create a layer to hold the Selected Catchment
      const selectedCatchment = {
        key: "selectedCatchment",
        name: "Report Isochrone",
        display: true,
        format: "geojson",
        srid: "4326",
        zIndex: 99,
        style: {
          theme: {
            type: "categorized",
            field: "type",
            cat: {
              "Geom 1": {
                style: {
                  strokeColor: "#000000",
                  strokeWidth: 1,
                  fillColor: "#F49D37",
                  fillOpacity: 0.2,
                },
              },
              "Geom 2": {
                style: {
                  strokeColor: "#000000",
                  strokeWidth: 1,
                  fillColor: "#F49D37",
                  fillOpacity: 0.2,
                },
              },
            },
          },
        },
      };

      // filter the infoj to get the selected catchment
      let catchmentGeom = location.infoj.find(
        (entry) =>
          entry.field === 
          selectedCatchmentLookup[selectedCatchmentChoice.value].geom
      ).value;

      catchmentGeom = JSON.parse(catchmentGeom)

      // Add feature to layer source.
      selectedCatchment.features = [{
        type: 'Feature',
        geometry: catchmentGeom,
        id: 1,
        properties: {
          type: selectedCatchmentLookup[selectedCatchmentChoice.value].type,
        }
      }]

      // Add the selected catchment to the map
      await locationMap.addLayer([selectedCatchment]);
```

Steps to produce this: 
* You will need to get the relevant value from the `infoj` of the `location`. This could be a field that holds the name of the geometry or just selecting a single geometry for use. 
* Then, create a new `geoJSON` layer.
* Then, create the layer config, giving the layer a `key`, `name`, `srid`, `format`, and `style` either using a default style if you don't have multiple options, or a `categoric` theme if you do.
* Then, Get the value of that particular geometry from the `infoj`, either using a lookup where you have multiple options, or simply by selecting using the `field` from the `infoj`.
* Then, parse the geometry to JSON to enable it to be drawn as a geometry on the map. 
* Then, we add the geometry to the `features` of the layer, giving it an arbitrary id of 1, and providing the value to style on in the `properties`. 
* Finally, we add the layer to the map (locationMap in this example) in question. 

### Adding Legends
* It is possible to add Legends to the maps in a Report. 
* First, create a legend objectselecting the layer from the `locationMap` (in this case "sites") and selecting the style theme. 
* Then, append this object to the `location-map` div element, with a class of "map legend box-shadow". 
``` js 
  // Create legend for map.
      const locationMap_legend = mapp.ui.layers.legends[
        locationMap.layers["sites"].style.theme.type
      ](locationMap.layers["sites"]);

      // Add legend to retail map.
      document.getElementById("location-map").append(mapp.utils.html.node`
        <div class="map legend box-shadow">${locationMap_legend }`);
```

#### Adding multiple layers to the same legend
* Its possible to add multiple layers to the same legend
* First, create a legend array of the layers. 
* Then, append this object to the `location-map` div element, with a class of "map legend box-shadow". 
``` js

    // Add the layers needed for the legend and push them on the legend array
    const poiLayers = new Set(["layer1", "layer2"])
    
    map_legend = [];
      poiLayers.forEach(
        entry => {
          map_legend .push(mapp.ui.layers.legends[
            map.layers[entry].style.theme.type
          ](map.layers[entry]));
        }
      );

    // Add legend.
    document.getElementById("location-map").append(mapp.utils.html.node`
    <div class="map legend poi box-shadow">${map_legend}`);
```

### Dataviews From Layer
* It is possible to get `infoj` dataview elements from the location and call directly into the Report. 
* As such, all queries used to create charts or tables should be added to the `layer.json` directly, tested and then add `skipEntry:true` to hide them from the `infoj` panel.
* Here, you simply need to write the name of the target for the `dataview` into either the Tables section or Charts section below, and then will be drawn into the div element in the report directly. 

``` js 
  //////////////// DATAVIEWS ////////////////
      // Create tables.
      location.infoj
        .filter((entry) =>
          new Set([
            "location-table",
          ]).has(entry.target)
        )
        .forEach((entry) =>
          mapp.ui.Dataview(entry).then((table) => table.update())
        );

      // Create charts.
      location.infoj
        .filter((entry) =>
          new Set([
            "location-chart",
          ]).has(entry.target)
        )
        .forEach((entry) =>
          mapp.ui.Dataview(entry).then((chart) => chart.update())
        );
```
* Should you choose to change the colors of a chart to suit a report you must call ChartJs.update() rather than just chart.update() since the colours come from the datasets and not the chart options.

``` js 
        // Find Chart from infoj
        const chartName = location.infoj.find((i) => i.target === "chart-target");

        // Load chart
        await mapp.ui.Dataview(chartName);

        // Load Data
        await chartName.update();

        // Change colour after a slight delay
        chartName.ChartJS.config._config.data.datasets[0].borderColor = "#F2FC"; // Replace with chosen hex code
        chartName.ChartJS.config._config.data.datasets[0].backgroundColor = "#F2FC"; // Replace with chosen hex code
        chartName.ChartJS.update();
```

### Toggleable Layers
This code section allows you to select multiple layers to toggle their display on the map within the report. 

```js
const layer_dropdown = mapp.ui.elements.dropdown({
      multi: true,

      // Create entries from mapview.layers object values.

      entries: Object.values(locationMap.layers).map(layer => ({
        title: layer.name,
        option: layer.key,
        selected: layer.display
      })),
      
      // Options are an array of selected layer keys.
      callback: (e, options) => {

        // Iterate through the mapview layer.
        Object.values(locationMap.layers).forEach(layer => {

          // Show layer if in set from options has layer.key
          // Otherwise hide layer.
          new Set(options).has(layer.key) ? layer.show() : layer.hide();
        })

      }
    }); 

// Output to report location
document.getElementById("dropdown-element").innerHTML = layer_dropdown;

```
* Update `locationMap` to the name of the `Mapview` you have created, and this will be defined.
* You will then need to output this dropdown element into a named `div` element.

## Configuration Changes in Releases
This section will outline the framework changes in each release, and what they mean for those configuring instances using the XYZ Framework.
The technical release notes can be found [here](https://github.com/GEOLYTIX/xyz/releases).

### V4.5.0 
TBC 
#### Cluster Layer Fade 
* Cluster layers now support a fade value, which can be `true` or can be set to a numeric value in milliseconds.
* By default the fade is just set to the time it takes for the data to reload. 
* `fade` - This will fade in and out the clusters when you zoom in, which helps for the user experience. 

### V4.4.0 
11/05/2023

#### Fieldfx in Themes Removed
* `fieldfx` is no longer supported in `style`. 
* Instead, we must now use a `template` in the `templates` section of the `workspace.json` and use a lookup for it. 
* In this example below, `theme_thematic` is found in the `templates` section of the `workspace.json` file as:<br> 
` "theme_thematic": {"case when field is null then 0 else field*100 end"}`

This is configured as follows: 
``` json 
"style": {
    "themes": {
        "theme_key": {
            "title": "Theme",
            "type": "graduated",
            "field": "theme_thematic",
            "cat_arr": [
                {
                    "value": -200,
                    "label": "Decrease",
                    "style": {
                        "fillColor": "#e7d4e8"
                    }
                },
                {
                    "value": 0,
                    "label": "Increase of 0 to 10%",
                    "style": {
                        "fillColor": "#d9f0d3"
                    }
                },
                {
                    "value": 10,
                    "label": "Increase of 10 to 25%",
                    "style": {
                        "fillColor": "#a6dba0"
                    }
                },
                {
                    "value": 25,
                    "label": "Increase of 25 to 100%",
                    "style": {
                        "fillColor": "#5aae61"
                    }
                },
                {
                    "value": 100,
                    "label": "Increase of over 100%",
                    "style": {
                        "fillColor": "#1b7837"
                    }
                }
            ]
        }
    }
}
```
#### Merge Locale Templates
* We used to put the locale set up for every locale within the `workspace.json` file in the `locales` section. 
* It is now possible to separate the locales into separate files and provide those templates in the `templates` section of the `workspace.json` file. 
* This helps to limit the size of the `workspace.json` file. 
* This is configured as follows: 
``` json
{
    "templates": {
        "uk": {
            "src": "file_path/uk.json"
        }
    },
    "locales": {
        "uk": {}
    }
}
```

#### Default Locale
* It is now possible to provide a default locale via the `locale` object in the `workspace.json`. 
* This default locale will then be merged into every locale you provide in the `locales` section.
* This is highly useful for multi-country instances that follow a standard structure. 

#### Default Plugins
* It is now possible to provide a default array of plugins via the `plugin` object in the `workspace.json`.
* This default plugins array will then be merged into every locale you provide in the `plugins` section.
* This is highly useful for removing code duplication where you provide the same `plugins` array to every locale.

#### Added flexbox CSS to Legends
* By default, the legend will be drawn as inline with the icon and text next to each other. 
* However, it is now possible to use flexbox CSS to change the way this is displayed.
* Typically we suggest using this set up when you have a longer legend, as it fills the space better.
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
            "cat": {
                "Cat_one": {
                    "style": {
                        "fillColor": "#000000"
                    }
                },
                "Cat_two": {
                    "style": {
                        "fillColor": "#000000"
                    }
                }
            }
        }
    }
}
```

#### Layer Z Filter
* A `z_field` key has been added to the layer options. This allows you to provide a field on the database for controlling which geometries are shown.
* The `z_field` on the database must be an `integer` field, and the value shown on the database is the value at which that data will begin being shown. 
This is configured as follows: 
``` js 
"z_field": "zoomlevel"
```

#### Tabulator Date Formatter and Filter
* A formatter of `date` has been added to the Tabulator tables options. 
* This requires a `bigint` format field to be used. 
* A headerFilter of `date` has been added too, to subset the data shown in the table. 
* A full list of formatterParams for dates can be found [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat).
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
* `layer.edit` has been replaced with `layer.delete`. 
* You will see a console warning for this to update if incorrectly configured. 

#### Layer.edit.delete to Layer.deleteLocation
* `layer.edit.delete` has been replaced with `layer.deleteLocation`. 
* You will see a console warning for this to update if incorrectly configured. 

#### Labelling Modify Geometry Button and Draw Options
* It is now possible to provide labels via the configuration to the ModifyBtnOnly object on an `infoj` `geometry` entry. 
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

* You can also provide labels to the `layer.draw` types too. This is configured as follows using the `label` within the method.
``` json  
   "draw": {
            "polygon": {
              "label": "Add Polygon Now"
           }
   }
```

#### WKT Layer Format
* `format: wkt` should now be the default layer format for point data as this is much faster than cluster. 
* `format: cluster` should only be used if the layer crashes when using `format: wkt`. <br>
The configuration for this is as follows: 
``` json 
{
  "format": "wkt",
  "table": "schema.table_name",
  "geom": "geom_p_4326",
  "srid": "4326",
  "qID": "id",
  "cluster": {
    "label": "field",
    "distance": 10
  }
}
```

#### Cluster Layer Changes
* `cluster_dbscan` and `cluster_kmeans` have been removed in favour of `cluster.resolution`. 
* Cluster layers must now be in the 3857 projection, 4326 projection is no longer supported.

### V4.3.0
22/03/2023 
#### MapLibre Format
The Mapbox Tiles `format:"mbtiles"` has been retired in favour of `format:"maplibre"`. <br>You will now see a console warning if you are still using the old format. <br>PLEASE DO NOT ignore this, and update format. 
<br>The new format is as follows:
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
* `format:"mbtiles"` is replaced with `format: "maplibre"`.
*  `"mbStyle": "mapbox://styles/XXX/XXX"` is replaced with `style : { "URL: "mapbox://styles/XXX/XXX"}`

#### ObjectMergeFromEntry
* This key will allow you to look up an entry type with a value, and then merge new information into this. 
<br>This will allow you to provide `queryparams` directly from the workspace for example into templates. 
* The original field you want to merge into will need to have a `objectMergeFromEntry` key with a unique value. 
``` json 
 {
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
}
```
* The merging `infoj` field will need to have a `type` that is the same value as the value of the `objectMergeFromEntry`. 
* Here, we are just merging different `queryparams` into the Rail Stations Dataview.
``` json 
 {
          "label": "Rail Stations",
          "queryparams": {
            "id": true,
            "group_field": "stat_type",
            "table": "geodata.uk_glx_geodata_transport_rail_stations a",
            "table_geom": "a.geom_p_4326",
            "boundary_table": "geodata.uk_glx_geodata_metrics_region b",
            "boundary_geom": "b.geom_4326"
          }
  }
```

#### Defaults
* You can now define default values for specific fields in the `edit` object of a layer.
* This is useful as it may potentially prevent the need for a trigger on the db-side. 
``` json 
{
    "edit": {
        "point": true,
        "delete": true,
        "defaults": {
            "field": "default_value"
        }
    }
}
```

#### Layer Panel Ordering
* You can now control the ordering of the panels shown in the layer using the `panelOrder` array. 
* This is useful as you can control where layer plugins (Icon Scaling or Cluster Scaling for example) appear in the panel order. 
* You MUST provide the order with the one you want at the bottom as the first entry in the array. 
The default ordering is `['draw-drawer','dataviews-drawer','filter-drawer','style-drawer','meta']` (So `meta` will be the first panel). 

#### Edit Placeholders 
* You can now provide a placeholder in the `edit` object of an infoj entry. 
``` json 
{
    "title": "title",
    "field": "field_name",
    "edit": {
        "placeholder": "Select from list",
        "options": [
            "A",
            "B"
        ]
    }
}
```

### V4.2.2 
07/03/2023
#### infoj_skip updates
The infoj_skip array allows you to also define define a list of types or groups to be skipped from the infoj of that layer, alongside previously allowing keys, fields or queries.
"layers":{
  "layer_key":{
    "infoj_skip": ["type_to_skip","group_to_skip"]
  }
}
### V4.2.1
02/03/2023

#### infoj_skip 
* The infoj_skip array allows you to define a list of keys, fields or queries to be skipped from the infoj of that layer. 
```json 
"layers":{
  "layer_key":{
    "infoj_skip": ["field_to_skip","key_to_skip","query_to_skip"]
  }
}
```
#### Template from Layer Key
* Please define the layer key within the `templates` section to the same as you call the layer in the `layers` section.
* This aids understanding and also allows you to remove the unnecessary duplication of `"template":"X"`.

``` json
{
  "templates": {
   "layer_key": { 
     "src":"layer.json",
     "dbs": "XYZ"
   }
 },
   "layers": {
   "layer_key":{}
  }
}
```
#### Default DBS Connection
* You can now provide a default `dbs` within the workspace (above the templates section right at the top).
* This will mean that this is used as the default, so any reference to the same `dbs` can be removed. 
```json
{
 "dbs": "XYZ",
 "templates": {
   "layer_key": { 
     "src":"layer.json"
   }
 },
 "layers": {
   "postal_areas":{}
  }
}
```

#### Not In (NI) Filter
* A Not In (NI) filter can now be used. 
``` json 
{
            "title": "title",
            "field": "field",
            "filter": {
                "type": "ni",
                "ni": [
                    "X",
                    "Y",
                    "Z"
                ]
            }
        }
```
#### Themes 
* All themes must now have a title provided, they will no longer default to the layer_key. 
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
* The Categoric theme will now check if you provide encoding in your configuration. 
* This means that you can use values from the database that contain '&' for example. (In the example below the value in the database is 'Sport & Leisure'.
* To encode an '&' use '%26'. 
* To encode a space use '%20'.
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
* Previously, you could define `download_csv:true` in the toolbar of Tabulator.
* You can now provide an object to `download_csv` instead if you wish to change how the download looks. 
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
* The location of core plugins has changed to https://geolytix.github.io/mapp. This requires a few configuration changes - please be careful and do these slowly! 
<br> To see what plugins are available visit: https://github.com/GEOLYTIX/mapp/tree/main/plugins
<br>1. Any plugins that point to `"plugins": ["${DIR}/plugins/js/whatever.js"]` need to change to `"plugins": ["${DIR}/plugins/whatever.js"]`
<br>2. You will need to update the `SRC_DIR: "/instance"` to `SRC_DIR: "https://geolytix.github.io/mapp"` in the environment settings.
<br>3. You will need to update the CSP search for `script-src` and before the first reference to `blob:;` after `script-src`, add 'geolytix.github.io' in  the environment settings.
<br>4. You will need to find the location in the `rewrites` section that looks like the code below.
```json
  {
      "source": "/instance_name/api/provider/:provider?",
      "destination": "/api/api.js"
    },
```
<br>Directly below the above code, paste this section (remember to change instance_name to the Instance Name).
``` json 
  {
      "source": "/instance_name/public/(.*)",
      "destination": "/$1"
    },
```
<br>4. You will need to re-deploy the DEV and LIVE sites.

#### Tabulator Clear Filters
* A button has been added that you can configure to display on Tabulator tableviews that allows headerfilters to be cleared. 
``` json 
"toolbar": {
   "clear_table_filters": true
}
```

### V4.2.0
**03/02/2023**

#### Cloudinary Folder
* You must now provide the ```cloudinary_folder``` on any infoj entries that wish to store information to Cloudinary.
``` json 
{
  "field": "images",
  "type": "images",
  "edit": true,
  "cloudinary_folder": "dev"
}
```

#### edit:isoline_here parameters
* On layers that have the ability to add ```isoline_here``` polygons, parameters you provide will override the defaults. 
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
* If you are using a templated layer but want to merge a style to the layer, you are now able to force this merged style to be the default style drawn on the layer.
* This is very useful as it allows you more flexibility when using templates.
* To do this, you just provide a ```theme``` value inside the style you are merging onto a templated layer.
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

### V4.1.1 
**13/01/2023**
#### tabulator - formatter: toLocaleString
* This will add thousand separators to the number (1000 becomes 1,000).

#### Meta tag for style thematics 
* You are able to provide a meta tag within style thematics to give more information.
* More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration#meta-tag)

#### offsetY and offsetX for style labels
* This means that you can move the location of labels - which is useful if they hide the icons in their current position. 
* offsetY will move the label on the Y axis.
<br>A negative value will move the label up from the centre of the geometry.
<br>A positive value will move the label down from the centre of the geometry.
* offsetX will move the label on the X axis.
<br>A negative value will move the label left from the centre of the geometry.
<br>A positive value will move the label right from the centre of the geometry.
* More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration#labels)

### V4.1.0 
**19/12/2022**
#### longClick functionality as default.
* This mean that if you longClick (hold left-mouse click over overlapping geometries) then a new custom popup will appear that will return the Layer Key and the ID of any overlapping geometries.

![image](https://user-images.githubusercontent.com/56163132/217215092-20c5c140-356c-4cbc-a5e5-200751c752a6.png)

#### table:true queryparam.
* This now allows you to assign ```table:true``` as a ```queryparams``` entry, which will be passed to a query. 
``` json 
      "queryparams": {
        "id": true,
        "table": true,
        "filter": true
      },
```
* This means that queries can be more flexible - written as ```select * from ${table}``` rather than hard-coding the table name and needing a different query for each different table name. 
* More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration#table-infoj-dataview)

#### Update Entry Plugin
* This allows you to add an infoj entry that will set the email address of the client who last edited a subset of fields of a location on the database. 
``` json 
{
            "type": "update_entry",
            "params": {
                "update_field": "last_change_user",
                "include_if_updated": ["site_name","comments"]
            }
}
```
* More information can be found [here](https://github.com/GEOLYTIX/xyz/wiki/Configuration/#update-entry)

#### Removed build files 
* Build files were removed from the directory to reduce conflicts in Pull Requests.
* This means when you pull any changes from the xyz main branch, you MUST always run ```npm run _build``` afterwards to build the most recent changes. 

### V4.0.0 
**18/11/2022**
This is the new framework version we will build all new instances on - V1,V2,V3 of the framework are no longer maintained.


