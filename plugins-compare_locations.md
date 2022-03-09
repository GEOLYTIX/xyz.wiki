The [compare_locations.js](https://github.com/GEOLYTIX/xyz/blob/snowpack/public/js/plugins/compare_locations.js) plugin will be called if a layer has a compare_locations object configuration.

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