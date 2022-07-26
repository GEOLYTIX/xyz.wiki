MAPP.UI is a library to build interfaces which extend the map component.

# [Dataview()](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/_dataview.mjs)

**mapp.ui.Dataview()** is a decorator method. The dataview provided as only argument `_this` will be decorated and returned to the caller.

The dataview decorator will attempt to get the **target** element by it's ID if provided as a string. A div with the dataview-target class is created and assigned as target parameter if no target element is either found or provided as instanceof HTMLElement.

The **dataview.update** method will execute a parametrised query assigned to the dataview and send the query response as data to the **dataview.setData** method.

With the **mapChange** flag set on the dataview an event listener will be added to the mapview Map element. The dataview.update method will be called on the changeEnd mapview event if the mapChange flag is set.

## [chart](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/dataviews/chart.mjs)

The async chart module will be called by the Dataview decorator method if a chart block is in the dataview `_this` object passed as arguments.

The chart method will append a canvas element to the dataview target. The chart block is merged with defaults for the chart before being passed as options argument with the canvas to [mapp.ui.utils.Chart()](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#chart-1). Plugins loaded by the Chart util are disabled by default and must be enabled in the chart configuration block. [Mapp.utils.merge()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#merge) will overwrite values of matching object keys.

```js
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

[mapp.ui.Dataview()](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#dataview) is a promise and must be awaited before calling the update command which will parameterise a query and passes the response as data to dataview.setData().

Calling the dataview.update() method is not required if data is already provided with the chart configuration passed as argument to mapp.ui.Dataview().

The [Chart.js documentation](https://www.chartjs.org/) provides more detailed configuration reference and samples.

Please visit our [codepen for more mapp.ui.Dataview() for charts](https://codepen.io/dbauszus-glx/pen/PoEBmpX).

```js
mapp.ui.Dataview({
 target: "myChart", // string or instanceof HTMLElement
 query: "myChartQuery", // query template in workspace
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

The async table module will be called by the Dataview decorator if a table block is in the dataview _this object argument. The table module will pass the dataview target, and the table configuration to [mapp.ui.utils.Tabulator()](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#tabulator).

```js
_this.Tabulator = await mapp.ui.utils.Tabulator(
 _this.target,
 _this.table
);
```

[mapp.ui.Dataview()](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#dataview) is a promise and must be awaited before calling the update command which will parameterise a query and passes the response as data to dataview.setData().

Calling the dataview.update() method is not required if data is already provided with the chart configuration passed as argument to mapp.ui.Dataview().

The [Tabulator documentation](http://tabulator.info/docs) provides more detailed configuration reference and samples.

Please visit our [codepen for more mapp.ui.Dataview() for tables](https://codepen.io/dbauszus-glx/pen/zYpeKbj).

If the selectable flag is set on the table a rowClick event will be added to the Tabulator instance. The event method uses the row data `id` and the `dataview.layer` to [get a location from the layer host](https://github.com/GEOLYTIX/xyz/wiki/MAPP#get). A dataview.rowSelect() method will short circuit this event. The rowSelect() callback will receive the event `e` and `row` as arguments.

If assigned to the dataview object the **setDataCallback()** method will executed of the dataview.setData() method; After the [Tabulator.setData()](http://tabulator.info/docs/5.1/update) method.

```js
mapp.ui.Dataview({
 target: "myTable", // string or instanceof HTMLElement
 query: "myTableQuery", // query template in workspace
 host: "https://geolytix.dev/latest", // must be defined for queries if not provided as layer.mapview.host
 table: {
  layout:"fitColumns", // default "fitData"
  selectable: true, // adds rowClick event to Tabulator instance.
  data: [
   { id: 1010000015, store_name: "Aldi Kingstanding Birmingham", town: "Birmingham" },
   //...more data rows
  ],
  columns: [
   {
    field: "id", // field must match the key in the data row
    title: "ID",
    headerSort: false // table column is not sortable; default true
   },
   { field: "store_name", title: "Store" },
   { field: "town", title: "Town" }
  ]
 }
})
```

## [toolbar](https://github.com/GEOLYTIX/xyz/tree/v4/lib/ui/dataviews)

# [elements](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/elements/_elements.mjs)

## card

## [chkbox](https://github.com/GEOLYTIX/xyz/blob/v4/lib/ui/elements/chkbox.mjs)
The chckbox module returns a `mapp.utils.html` that consists of an input with the class "checkbox".
The elements params are as follows: `data-id`, `disabled`, `checked`, `onchange` & `label`.

- `data-id` - Assigns an identifier to the data element.
- `disabled` - (true/false) will disable the element.
- `checked` - (true/false) will set the element as checked or not.
- `onchange` - Where additional logic for the checkbox goes.
- `label` - (text) will set the checkboxes label

eg.

```js
const checkbox = mapp.ui.elements.chkbox({
      data-id: 'data-id',
      label: 'label',
      checked: true || false,
      disabled: true || false,
      onchange: (checked) => {}
    })
```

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