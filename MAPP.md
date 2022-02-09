MAPP is a library for web mapping applications based on Openlayers map component.

# [Mapview(mapview:{})](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/mapview/_mapview.mjs)

```js
mapp.Mapview({
 host: '/mapp', // REQUIRED; Can be relative
 target: 'Map', // REQUIRED; Can be string or instanceOf HTMLElement
 hooks: true,
 locale: {
  extent: {
   north: 62, //lat
   east: 11, //lng
   south: 48, //lat
   west: -19, //lng
   mask: true,
  },
  view: {
   lat: 54.3,
   lng: -4,
   z: 4,
  },
  minZoom: 4,
  maxZoom: 18,
 },
 scrollWheelZoom: true,
 scalebar: 'metric', //'imperial'
 controls: [new ol.control.Zoom()], // Adds OL zoom control
 attribution: {
  target: document.querySelector("#Attribution > .attribution"),
  links: {
   [`XYZ v${mapp.version}`]: "https://geolytix.github.io/xyz",
   Openlayers: "https://openlayers.org",
  }
 }
})
```

* _layers_:{} 
* _locations_:{}

## Map
The mapview.Map control is an [OL Map interface](https://openlayers.org/en/latest/apidoc/module-ol_Map-Map.html) assigned during the mapview decoration.

Events:
* pointermove
* mouseout
* changeEnd
* moveend

## addLayer(layers)
The layers argument is either a single or an array of json layer as returned from the **/api/workspace/get/layer?** endpoint.
The json layer will be cloned before the mapview is assigned. Cloning allows for the same layer json to be added to multiple mapviews.
The json layer is passed as argument to [mapp.layer.decorate()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#decoratelayer). 
The layer will assigned to the _mapview.layers_ object for reference.
The _layer.display_ flag will be set according to the current mapp hooks if hooks are enabled for the mapview. The [layer.show()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#show) method will be called if _layer.display_ is truthy.

## fitView(extent, opt_options)
Fit the viewport of the mapview map control to the provided extent. The options argument is passed on to the OL [view.fit()](https://openlayers.org/en/latest/apidoc/module-ol_View-View.html#fit) method as opt_options. The options argument allows overriding defaults for the duration of the transition animation and viewport padding.

## geoJSON

## getBounds

## infotip

## interactions

### draw

### highlight

### modify

### zoom

## locate

## popup

# layer

A mapp layer is an interface for a single data layer which can be added to a mapview for display in the OL map control. Layer properties are referenced by various mapp methods.

* _display_:boolean; Whether a layer will be displayed when passed as an argument to [mapview.addLayers()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#addlayerlayers).
* _srid_:string; The projection of a layer's geometries.

## decorate(layer)

Methods will be assigned to the json layer argument.

A blank _layer.filter_ object will be assigned to the layer if not already set.

A layer style theme will be set from the style.themes if not already set.

The layer object is returned from the decorator.

### [show()](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/layer/show.mjs)

If layer's display property will be set to true.

The OL layer _layer.L_ will be added to the mapview OL map control.

A `displayTrue` event will be dispatched to the layer's view.

The layer.reload() method will be called.

The mapview.attribution is checked.

A hook is pushed to the current layers array if enabled for the layer's mapview.

### hide

### count

### hover

### tableCurrent

### tableMax

### tableMin

### zoomToExtent
    
## style

## format

### mbtiles

### tiles

### mvt

### cluster

### geojson

### grid

# location

## decorate

## get

## nnearest

# utils

## render

## html

## svg

## turf

### pointOnFeature

### kinks

## lodash

### merge

### cloneDeep

## copyToClipboard

## dataURLtoBlob

## here

## hexa

## loadPlugins

## mapboxGeometryFunction

## paramString

## polygonKinks

## promiseAll

## style

## svgSymbols

## verticeGeoms

## xhr

# hooks

# plugins