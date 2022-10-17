This Configuration Documentation section of the XYZ Documentation is designed to provide a workspace configuration-oriented documentation for those configuration MAPP V4 instances. It is provided as a one-stop shop for configuration understanding, it will not go into detail on how specific methods are called. If you wish to understand more from a technical standpoint please refer to the other documentation provided.

# Workspace Set Up and Locales
All MAPP instances are required to have a workspace.json file, think of this as the central location in which you define which layers to display to the user, any additional functionality they may need and controlling access to locales based on roles. 

The workspace file in its simplest form will look like this (assuming you wish to provide two locales): 

```js 
{
"locales": { 
    "locale_one": {}, 
    "locale_two": {} 
}
}
```

Please DO NOT use spaces in the locale names (use underscores instead). 

# Locales

A locale is what we call a separate dropdown in the left-hand panel of the mapp view that allows you to swap to a different geographic extent, layer configuration - and can be controlled by roles. 

## Locale Set Up

### Locale Naming
Locales can be named using: 
``` js 
"name": 'Locale Name'
```
Here is where you provide a locale name that is used for display on the dropdown, and can have spaces in the string.

### Locale Roles
Each locale can have roles associated with it to control access to the locale as a whole. 
You can also control access to layers within a workspace, see here if you wish to do that. 
``` js 
“roles”: {
	“role_name”: null
}
```
### Gazetteer 
The Gazetteer is the location in which you search (the magnifying glass on the left-hand panel).

#### Google Gazetteer 
We can provide Google Search using: 
``` js
“gazetteer”: {
“Provider”: “GOOGLE”,
“country”: ”GB”,
“placeholder”: ”e.g. London”,
“label”: true,
“streetview”: true
}
```
* Country should refer to the Google two-letter country code
* Placeholder should be set to "e.g. CAPITAL CITY" (Unless instructed otherwise)
* Label should be set to true (this ensures when you search google appears as the tag, so you know where the search response is from)
* Streetview: true will provide the streetview window in the location panel when you click the searched location.

#### Client Data Gazetteer 
You can also provide a datasets array to the gazetteer object which will allow you to select fields that the user can search on from configurable layers within the instance. 
``` js 
“Datasets”: [
{
	“layer”: 'layer_name',
	“table”: 'schema.table_name',
	“label”: 'id'
}
]
```
* Layer is the layer name used within the locale
* Table is the table you wish to search within (this is necessary as a layer can have multiple tables associated with it)
* Label is the field to search on.

### Geographic Extent 
``` "extent"``` is used to provide the limits to the map window (so a user cannot pan beyond this extent).

``` js
“extent”: {
	“north”: number,
	“east”:” number,
	“south”: number,
	“west: number
}
```

``` view``` is used to provide the centre of the map view.
```js 
“View”:{
	“lat”:number,
	“lng”:number
}

```

``` "MinZoom" ``` is used to provide the minimum zoom a user can zoom to. 
``` js 
“minZoom”: 5
```
``` "MaxZoom" ``` is used to provide the maximum zoom a user can zoom to. 
``` js
“maxZoom”: 18
```

### Map Controls
* ``` “Locator”: true ``` will add the locator icon to the mapp control panel.
* ```  “hide_layers”: true ``` adds the hide layer plugin to the mapp control panel.
* ```measure_distance``` allows the user to draw two points on the map window and return distance and time metrics between them from various providers.

### Measure Distance 
You can provide a range of configuration options for the Measure Distance. 
* In the ```tooltip```, you can alter the ```metrics```, ```units```, ```decimals```, ```suffix```.
* In the ```routes``` array, you can alter the ```provider```,```transportMode```, ```units```, ```convertTo```, ```decimals```, ```prefix```, ```suffix```, ```duration``` and ```style```.
``` js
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
 
## Plugins
The ```plugins``` array is used to provide an array of core or custom plugins to the locale. 
* Core plugins are provided using ``` “${DIR}/js/plugins/plugin_name.js” ```
* Custom plugins are provided using ``` “${PLUGINS}/folder/plugins_folder/plugin_name.js” ```


## Templates
We must provide a templates array within the workspace.json file which contains the file paths and database connection (dbs) we require for every layer used within the mapp instance. The ```dbs``` name comes from the dbs_connection name with the ```{TEMPLATES}``` from the ```SRC_TEMPLATES``` string in the client vercel-dev.json and vercel.json file in xyz_settings repository.

``` js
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
          // hidden: true
        }
}
```

* ```template``` refers to the template inside the ```templates``` object you wish to call
* ```name``` (optional) allows you to set the name to display on the map left hand panel (This can be provided within the layer.json file itself too)
* ```group``` (optional) allows you to set the group you wish to put this layer within.
* ```display``` (optional) allow you to set the layer to be displayed automatically. The default is ```false```
* ```hidden``` (optional) allows you to hide the layer from the left hand panel (This can be useful if you want to display specific information in a report but not to the end user).

# Layer Configuration