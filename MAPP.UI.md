MAPP.UI is a library to build interfaces which extend the map component.

# [Dataview](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/_dataview.mjs)

mapp.ui.Dataview() is a decorator method. The dataview provided as only argument (__this_) will be decorated and returned to the caller.

The dataview decorator will attempt to get the **target** element by it's ID if provided as a string. A div with the dataview-target class is created and assigned as target parameter if no target element is either found or provided as instanceof HTMLElement.

The **dataview.update** method will execute a parametrised query assigned to the dataview and send the query response as data to the **dataview.setData** method.

With the **mapChange** flag set on the dataview an event listener will be added to the mapview Map element. The dataview.update method will be called on the changeEnd mapview event if the mapChange flag is set.

## [chart](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/chart.mjs)

The dataview module will create ...

```js
mapp.ui.Dataview({
 target: 'myChart', // string or instanceof HTMLElement
 query: "chartdata", // query template must be available in locale.
 host: "https://geolytix.dev/latest", // must be defined for queries if not provided as layer.mapview.host
 chart: {
  data: {
   type: "pie" // default is bar
   labels: ["Owner Occupied", "Renting", "Social", "Rent Free"],
   datasets: [
    { 
     data: [0.4168, 0.2782, 0.2912, 0.0137]
     backgroundColor: ["#cddc39", "#00bcd4", "#ffc107", "#33691e"]
    }
   ]
  }
 }
})
```

## [table](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/table.mjs)

## [toolbar](https://github.com/GEOLYTIX/xyz/tree/v4/lib/ui/dataviews)

# [elements](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/elements/_elements.mjs)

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