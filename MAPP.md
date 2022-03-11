MAPP is a library for web mapping applications based on Openlayers map component.

# [Mapview(mapview:{})](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/mapview/_mapview.mjs)

Mapview is a decorator method. Methods and properties are assigned to the mapview object provided as argument. The decorated mapview object is returned.

```js
export default (mapview) => {

  Object.assign(mapview, {
    srid: mapview.locale.srid || '3857',
    addLayer,
    fitView,
    geoJSON,
    getBounds,
    infotip,
    locate,
    popup,
    layers: {},
    locations: {},
    interactions: {
      highlight: _highlight.bind(mapview),
      draw: _draw.bind(mapview),
      modify: _modify.bind(mapview),
      zoom: _zoom.bind(mapview),
    }
  })
```

Valid mapview keys and values are:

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
  target: document.getElementById('Attribution'),
  links: {
   [`XYZ v${mapp.version}`]: "https://geolytix.github.io/xyz",
   Openlayers: "https://openlayers.org",
  }
 }
})
```

## Map
The _mapview.Map_ control is an [OL Map interface](https://openlayers.org/en/latest/apidoc/module-ol_Map-Map.html) assigned by the Mapview decorator.

### pointermove[event]
The _mapview.Map_ pointermove event updates the _mapview.position_ and _mapview.pointerLocation_ properties when triggered.

### mouseout[event]
The _mapview.Map_ mouseout event sets the _mapview.position_ and _mapview.pointerLocation_ properties to null when triggered.

### changeEnd[event]
The _mapview.Map_ changeEnd event updates the lat, lng, and z URL view hooks when triggered.

### moveend[event]
The _mapview.Map_ moveend event debounces the changeEnd evnt.

## layers:{}
_mapview.layers_ is a key/value list of layers which have been added to a mapview with the _mapview.addLayer_ method. The layer key can be used to lookup a layer in the list.

## locations:{}
_mapview.locations_ is a key/value list of selected locations. A location key is composed of the location's layer key and id (eg. `stores|23`). The _mapp.location.get_ method will add a location to the locations list.

## [addLayer(layers)](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/mapview/addLayer.mjs)
A single layer, or an array of layers provided as argument to the _mapview.addLayer_ method will be cloned and assigned to the _mapview.layers_ list. The _layer.display_ flag will be set according to the current mapp hooks if hooks are enabled for the mapview. The [layer.show()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#show) method will be called if _layer.display_ is truthy.

## [fitView(extent, opt_options)](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/mapview/fitView.mjs)
Fits view[port] of the _mapview.Map_ control to the provided extent. The options argument is passed on to the OL [view.fit()](https://openlayers.org/en/latest/apidoc/module-ol_View-View.html#fit) method as opt_options. The options argument allows to override defaults for the duration of the transition animation and viewport padding.

## [geoJSON(params)](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/mapview/geoJSON.mjs)
The _mapview.geoJSON_ method reads a single geoJSON geometry provided as _params.geometry_. The geometry will be transformed to the _mapview.srid_ projection if an SRID/EPSG code is provided as _params.dataProjection_. The zIndex for the layer can provided as param. A new OL vector source and layer will be created. The layer will be added to the _mapview.Map_ and returned. The style for the vector layer must be provided as _params.Style_.

```js
mapview.geoJSON({
 zIndex: infinity,
 geometry: {
  type: 'Point',
  coordinates: entry.value,
 },
 dataProjection: '4326' // EPSG|SRID
 // The Style param must be provided as OL Style object.
 Style: mapp.utils.style({
  strokeColor: "#F00",
  strokeWidth: 2,
 })
})
```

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