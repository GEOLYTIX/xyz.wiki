MAPP.UI is a library to build interfaces which extend the map component.

# [Dataview](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/ui/dataviews/_dataview.mjs)

mapp.ui.Dataview() is a decorator method. The dataview provided as only argument (__this_) will be decorated and returned to the caller.

The dataview decorator will attempt to get the **target** element by it's ID if provided as a string. A div with the dataview-target class is created and assigned as target parameter if no target element is either found or provided as instanceof HTMLElement.

The **dataview.update** method will execute a parametrised query assigned to the dataview and send the query response as data to the **dataview.setData** method.

With the **mapChange** flag set on the dataview an event listener will be added to the mapview Map element. The dataview.update method will be called on the changeEnd mapview event if the mapChange flag is set.

## [chart](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/ui/dataviews/chart.mjs)

## [table](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/ui/dataviews/table.mjs)

## [toolbar](https://github.com/GEOLYTIX/xyz/tree/snowpack/lib/ui/dataviews)

# [elements](https://github.com/GEOLYTIX/xyz/blob/snowpack/lib/ui/elements/_elements.mjs)

## card

## chkbox

## contextMenu

## drawer

## drawing

## dropdown

## dropdown_multi

## isoline_params_here

## isoline_params_mapbox

## legendIcon

## slider

## slider_ab

# layers

## view

## listview

## filters

## panels

### edit

### style

### filter

### reports

### dataviews

## styles

### categorized

### graduated

### grid

### basic

# locations

## view

## listview

## entries

# utils

## Chart

## Tabulator

## idleMask

## imagePreview

## resizeHandler

# Tabview

# gazetteer