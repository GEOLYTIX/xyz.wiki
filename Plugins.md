Plugins can be used to extend the functionality of the mapp and mapp.ui libraries.

Plugins can be defined in the locale object of a workspace.

```js
"plugins": [
 "${PLUGINS}/js/plugins/cluster_panel.js",
 "${PLUGINS}/js/plugins/measure_distance.js",
 "${PLUGINS}/js/plugins/draw_circle_element.js"
]
```

The [loadPlugins](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/utils/loadPlugins.mjs) util requires an array of plugin locations to be loaded. The script for the default view will load all plugins from the current locale.

The default view script will then check whether any locale keys match plugins methods assigned to _mapp.plugins_ object. Matching plugin methods are executed with the value of the plugin key and the mapview provided as arguments.

```js
await mapp.utils.loadPlugins(locale.plugins);

Object.keys(locale).forEach((key) => {
 mapp.plugins[key] && mapp.plugins[key](locale[key], mapview);
});
```

If a layer object is decorated a check will also be run to check whether custom layer keys match loaded plugins. The layer is provided as argument to the plugin method.

```js
Object.keys(layer).forEach((key) => {
 mapp.plugins[key] && mapp.plugins[key](layer);
});
```

Plugins are modules which export as default an IIFE (Immediately Invoked Function Expression). Plugins maybe methods to be called when a locale is loaded, or a layer is decorated. Plugins may also add custom methods to the mapp.ui library or compose mapp methods from existing methods.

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

## [cluster_panel](https://github.com/GEOLYTIX/xyz/blob/snowpack/public/js/plugins/cluster_panel.js)

The cluster_panel plugin adds the _cluster_panel_ to _mapp.ui.layers.panels_.

If configured in the layer configuration a panel will be added to the layer view.

```js
"cluster_panel": true
```

## [draw_circle_element](https://github.com/GEOLYTIX/xyz/blob/snowpack/public/js/plugins/draw_circle_element.js)

The draw_circle_element plugin adds the _circle_from_center_ method to _mapp.ui.elements.drawing_. If defined in the layers edit object, a draw circle from center control will be added to the draw panel of a location view. It is possible to define the default unit and value.

```js
"edit": {
 "circle_from_center": {
  "units": "km",
  "radius": 500
 }
}
```

## [hide_layers](https://github.com/GEOLYTIX/xyz/blob/snowpack/public/js/plugins/hide_layers.js)

The hide_layers plugin adds a button to the btn column in the default view. The _layer.view.style_ of layers in the _mapviews.layers_ list which are set to `display:false` will be set to `display:none`. The style layer group views with all containing layers hidden will also be set to `display:none`. Deactivating the hide_layers method will reset the _style.display_ properties. The plugin is activated if the hide_layers flag is set in the workspace locale.

```js
"hide_layers": true
```

## [measure_distance](https://github.com/GEOLYTIX/xyz/blob/snowpack/public/js/plugins/measure_distance.js)

The measure_distance plugin adds a button to the btn column in the default view. If activated, a custom interaction allows to draw a line segment, and shows the length of the geometry as a tooltip. The tooltip and units can be configured with the `measure_distance` key in the locale. The `hereRoute` key can be set with a value to draw an associated route along the waypoints of the linestring geometry from the drawing interaction.

```js
"measure_distance": {
 "tooltip": "length",
 "units": "metric",
 "hereRoute": "pedestrian" // or "car"
}
```

## [reset_view](https://github.com/GEOLYTIX/xyz/blob/snowpack/public/js/plugins/reset_view.js)

The reset_view plugin adds a button to the btn column in the default view. Button click will prompt for a reset of the view. Confirmation will strip all hooks from the URL and reload the browser location.