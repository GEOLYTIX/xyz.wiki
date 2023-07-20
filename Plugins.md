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
