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

## addLayer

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