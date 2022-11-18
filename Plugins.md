Plugins can be used to extend the functionality of the mapp and mapp.ui libraries.

Plugins are modules which export as default an IIFE (Immediately Invoked Function Expression).

Within the IIFE a plugin can be assigned to the mapp.plugins object extend or replace methods in lookup objects such as [mapp.ui.locations.entries](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#entries).

```js
export default (function(){

 // This plugin will be called if the locale has the hide_layers key.
 mapp.plugins.hide_layers = (options, mapview) => {
  // hide_layers script
 }

 // This plugin will be called if a layer with the compare_locations key is decorated.
 mapp.plugins.compare_locations = layer => {
  // compare_locations script
 }

 // A custom panel script will be added to the mapp.ui.layers.panels
 mapp.ui.layers.panels.cluster_panel = layer => {
  // cluster_panel script
 }

})()
```

# Loading plugins

Plugins are loaded as dynamic imports. The [loadPlugins](https://github.com/GEOLYTIX/xyz/wiki/MAPP#loadplugins) util will attempt to import modules from an array of resource locators.

```js
"plugins": [
 "${PLUGINS}/js/plugins/cluster_panel.js",
 "${PLUGINS}/js/plugins/measure_distance.js",
 "${PLUGINS}/js/plugins/draw_circle_element.js"
]
```

The default view script will load all modules from the locale plugins array.

```js
await mapp.utils.loadPlugins(locale.plugins);

Object.keys(locale).forEach((key) => {
 mapp.plugins[key] && mapp.plugins[key](locale[key], mapview);
});
```

## Layer plugins

The [mapp.layer.decorate](https://github.com/GEOLYTIX/xyz/wiki/MAPP#decoratelayer) method will check whether any keys on the layer matches a mapp.plugins method and will call that method with the JSON layer as only argument. Configuration for these plugins should be as an object assigned to the key. For example a plugin which assigns a custom style method to a layer could have a resource locator for a svg as configuration.

```js
"custom_style": {
 svg: "https://geolytix.github.io/MapIcons/pins/red.svg"
}
```

The layer view does not exist when a layer is decorated. Layer views are created by the mapp.ui library. A layer view plugin should be assigned to mapp.ui.layers.panels. The layer view creation method will call the panels method with the JSON layer as only argument.

## Location plugins

Location plugins should be assigned to mapp.ui.locations.entries. The entry which has a location and associated layer as argument will be passed with any custom configuration to the entries plugin method.

# Core plugins

Core plugins are selection of common plugins provided with the XYZ repository in the public directory.

## [cluster_panel](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/cluster_panel.js)

The cluster_panel plugin adds the _cluster_panel_ to _mapp.ui.layers.panels_.

If configured in the layer configuration a panel will be added to the layer view.

```js
"cluster_panel": true
```

## [compare_locations](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/compare_locations.js)

The compare_locations plugin will be called if a layer has a compare_locations object configuration.

A fields array is required for the plugin. The title value is used for the first column in a comparison table.

A tab will be created in a tabview if the tabview target is configured and found.

The tab will be displayed when the display flag is set as true.

```js
"compare_locations": {
 "target": "tabview",
 "display": true,
 "fields": [
  {
   "field": "rp_name",
   "title": "Name"
  },
  {
   "field": "rp_type",
   "title": "Type"
  },
  {
   "field": "classbrass",
   "title": "Class/Brass"
  }
 ]
}
```

A map object is assigned to the compare_locations object. The map stores location values with their key `layer|id`

The add_location method requires a location with a hook value as key. Matching infoj values will be mapped to the fields array and stored in the _compare_locations.map_.

The remove_key method requires a location key and will remove that key and associated values from the _compare_locations.map_.

The draw_callback is called after a location is added or removed from the _compare_locations.map_.

```js
Object.assign(layer.compare_locations,{
 map: new Map(),
 add_location,
 remove_key,
 draw_callback: drawTable
})
```

The default callback is drawing a table in the tab panel.

A _add_to_comparison_ method will be added to _mapp.ui.locations.entries_. If defined a type entry in the layer's infoj array a button will be returned from the entry method. The button will call the _add_location_ method with the entry's location as argument.

```js
"infoj": [
 {
  "type": "add_to_comparison"
 }
]
```

## [draw_circle_element](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/draw_circle_element.js)

The draw_circle_element plugin adds the _circle_from_center_ method to _mapp.ui.elements.drawing_. If defined in the layers edit object, a draw circle from center control will be added to the draw panel of a location view. It is possible to define the default unit and value.

```js
"edit": {
 "circle_from_center": {
  "units": "km",
  "radius": 500
 }
}
```

## [hide_layers](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/hide_layers.js)

The hide_layers plugin adds a button to the btn column in the default view. The _layer.view.style_ of layers in the _mapviews.layers_ list which are set to `display:false` will be set to `display:none`. The style layer group views with all containing layers hidden will also be set to `display:none`. Deactivating the hide_layers method will reset the _style.display_ properties. The plugin is activated if the hide_layers flag is set in the workspace locale.

```js
"hide_layers": true
```

## [measure_distance](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/measure_distance.js)

The measure_distance plugin adds a button to the btn column in the default view. If activated, a custom interaction allows to draw a line segment, and shows the length of the geometry as a tooltip.

[mapp.utils.convert()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#convertvalue-params) is used to convert the length of the drawn geometry.

The straight line distance and tooltip are defined in the tooltip entry.

It is possible to provide additional `routes[]` to be provided by a API. At current the [Here Routing API](https://developer.here.com/documentation/routing-api/dev_guide/index.html) `provider: 'here'` and the [Mapbox Navigation/Directions API](https://docs.mapbox.com/api/navigation/directions/) `provider: 'mapbox'` are supported. Both API require a key. The Here key must be provided as environment variable. The Mapbox key must be provided as `accessToken` key-value in the route entry. Key-values for the conversion and display of the measured route distance are set in the route entry.

```js
      "measure_distance": {
        "tooltip": {
          "units": "meter",
          "convertTo": "miles",
          "decimals": 2,
          "suffix": " miles"
        },
        "routes": [{
          "provider": "mapbox",
          "accessToken": "pk.eyJ1IjoiZGJhdXN6dXMiLCJhIjoiY2t3NmJqZ3N4MG9zeDJ1bGprdzQ2ODllMCJ9.3xhSOxQLx1Egv5i8W7B57A",
          "style": {
            "color": "#f00"
          },
          "prefix": "Mapbox: "
        },{
          "provider": "here",
          "units": "meter",
          "convertTo": "miles",
          "decimals": 2,
          "suffix": "miles",
          "duration": "minutes"
        },{
          "provider": "here",
          "transportMode": "pedestrian",
          "units": "meter",
          "convertTo": "miles",
          "decimals": 2,
          "prefix": "Walking ",
          "suffix": "miles",
          "duration": "hours"
        },
        {
          "provider": "mapbox",
          "profile": "mapbox/walking",
          "accessToken": "pk.eyJ1IjoiZGJhdXN6dXMiLCJhIjoiY2t3NmJqZ3N4MG9zeDJ1bGprdzQ2ODllMCJ9.3xhSOxQLx1Egv5i8W7B57A",
          "units": "meter",
          "convertTo": "miles",
          "decimals": 2,
          "suffix": "miles",
          "duration": "hours"
        }]
      },
```

## [reset_view](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/reset_view.js)

The reset_view plugin adds a button to the btn column in the default view. Button click will prompt for a reset of the view. Confirmation will strip all hooks from the URL and reload the browser location.

## [mvt_select_tab](https://github.com/GEOLYTIX/xyz/blob/main/public/js/plugins/mvt_select_tab.js)

Clones mvt layer for the selection of multiple locations. A custom highlight interaction will populate a set of location IDs. Styling will be applied to selected locations only in the cloned layer. A tab with a table will be added to the tab view and added to the layer's tabs. A query template for the table view must be added to the workspace. The table, query, and params are defined in the plugin entry in layer configuration in the workspace.

The reset_view plugin adds a button to the btn column in the default view. Button click will prompt for a reset of the view. Confirmation will strip all hooks from the URL and reload the browser location.