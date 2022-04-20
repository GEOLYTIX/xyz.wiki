MAPP.UI is a library to build interfaces which extend the map component.

# [Dataview](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/_dataview.mjs)

mapp.ui.Dataview() is a decorator method. The dataview provided as only argument (__this_) will be decorated and returned to the caller.

The dataview decorator will attempt to get the **target** element by it's ID if provided as a string. A div with the dataview-target class is created and assigned as target parameter if no target element is either found or provided as instanceof HTMLElement.

The **dataview.update** method will execute a parametrised query assigned to the dataview and send the query response as data to the **dataview.setData** method.

With the **mapChange** flag set on the dataview an event listener will be added to the mapview Map element. The dataview.update method will be called on the changeEnd mapview event if the mapChange flag is set.

## [chart](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/chart.mjs)

The async chart module will be called by the Dataview decorator method if a chart block is present in the dataview (_this) argument.

The chart method will append a canvas element to the dataview (__this_) target. The chart block is merged with defaults for the chart before being passed as options argument with the canvas to [mapp.ui.utils.Chart()](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#chart-1). Plugins loaded by the Chart util are disabled by default and must be enabled in the chart configuration block. [Mapp.utils.merge()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#merge) will overwrite values of matching object keys.

```
  const canvas = _this.target.appendChild(mapp.utils.html.node`<canvas>`);

  _this.ChartJS = await mapp.ui.utils.Chart(canvas, mapp.utils.merge({
    type: "bar",
    options: {
      plugins: {
        legend: {
          display: false
        },
        datalabels: {
          display: false
        }
      }
    }
  }, _this.chart));
```

mapp.ui.Dataview is a promise and must be awaited before calling the update command which will parameterise a query and passes the response as data to chart.setData().

Calling the dataview.update() method is not required if data is already provided with the chart configuration passed as argument to mapp.ui.Dataview().

The [ChartJS documentation](https://www.chartjs.org/) provides more detailed configuration reference and samples.

Please visit our [codepen for more mapp.ui.Dataview()](https://codepen.io/dbauszus-glx/pen/PoEBmpX) samples.

```js
mapp.ui.Dataview({
 target: "myChart", // string or instanceof HTMLElement
 query: "chartdata", // query template must be available in locale
 host: "https://geolytix.dev/latest", // must be defined for queries if not provided as layer.mapview.host
 chart: {
  data: {
   type: "pie", // default is bar
   labels: ["Owner Occupied", "Renting", "Social", "Rent Free"],
   datasets: [
    { 
     data: [0.4168, 0.2782, 0.2912, 0.0137], // implicit data, not from query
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

## [Chart](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/utils/Chart.mjs)

Upon initialization the utility module will check whether Chart is assigned to the global window object and return. [Chart.js](https://github.com/chartjs) and additional plugins will be dynamically [imported from skypack](https://www.skypack.dev/view/chart.js) if not already loaded from a link in the document head.

## [Tabulator](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/utils/Tabulator.mjs)

Upon initialization the utility module will check whether Tabulator is assigned to the global window object and return. [Tabulator](https://github.com/olifolkerd/tabulator) and additional plugins will be dynamically [imported from skypack](https://www.skypack.dev/view/tabulator-tables) if not already loaded from a link in the document head.

## idleMask

## imagePreview

## resizeHandler

# Tabview

# gazetteer