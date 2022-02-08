MAPP is a library for web mapping applications based on Openlayers map component.

# Mapview

The Mapview method will decorate the params argument as a Mapview control which is returned.

    host: params.host || '',
    node: params.target,
    hooks: params.hooks,
    locale: params.locale,
    srid: locale.srid || '3857',
    layers: {},
    locations: {},

## addLayer(layers)
The layers argument is either a single or an array of json layer as returned from the **/api/workspace/get/layer?** endpoint.
The json layer will be cloned before the mapview is assigned. Cloning allows for the same layer json to be added to multiple mapviews.
The json layer is passed as argument to mapp.layer.decorate(). 
The layer will assigned to the _mapview.layers_ object for reference.
The _layer.display_ flag will be set according to the current mapp hooks if hooks are enabled for the mapview. The **layer.show()** method will be called if _layer.display_ is truthy.

## fitView(extent, opt_options)
Fit the viewport of the mapview map control to the provided extent. The options argument is passed on to the OL [view.fit()](https://openlayers.org/en/latest/apidoc/module-ol_View-View.html#fit) method as opt_options. The options argument allows overriding defaults for the duration of the transition animation and viewport padding.

## geoJSON

## getBounds

## getZoom()
Return the zoom level from the mapview's OL map control.

## infotip

## interactions

### draw

### highlight

### modify

### zoom

## locate

## popup

# layers

## Layer

## add

## get

## style

## format

### mbtiles

### tiles

### mvt

### cluster

### geojson

### grid

# locations

## Location

## get

## select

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