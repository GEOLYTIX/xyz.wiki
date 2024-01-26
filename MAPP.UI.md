MAPP.UI is a library to build interfaces which extend the map component.

# [Dataview()](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/dataviews/_dataview.mjs)

**mapp.ui.Dataview()** is a decorator method.

The dataview object provided as argument `_this` must have a target key-value. The method will attempt to get an element by the target key-value as ID if provided as a string.

Data can be provided as key-value or queried.

**dataview.update()** will execute a parameterised query and provide the response as `data` argument to the **dataview.setData()** method.

The dataview.update() method will be called on the changeEnd mapview event if the `mapChange` flag is set in the dataview object.

## toolbar

tbc

## chart

A `chart` key-value object is used to configure a ChartJS dataview.

The chart method will append a canvas element to the dataview target into which the chart is rendered. The configuration of the chart will be merged with the default options as defined in the decorator method. 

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

## table

A `table` key-value object is used to configure a Tabulator dataview.

Before creating the Tabulator instance in the dataview target element the table method will iterate through the columns and assign a custom headerFilter method if matched in the mapp.ui.utils.tabulator.headerFilter object.

```js
  _this.table.columns.forEach(col => {

    if (typeof col.headerFilter === 'string' && mapp.ui.utils.tabulator.headerFilter[col.headerFilter]) {

      col.headerFilter = mapp.ui.utils.tabulator.headerFilter[col.headerFilter](_this)
    }

  })

  _this.Tabulator = await mapp.ui.utils
    .Tabulator(_this.target, Object.assign({
      //renderVertical: 'basic',
      renderHorizontal: 'virtual',
    }, _this.table));
```

The [Tabulator documentation](http://tabulator.info/docs) provides more detailed configuration reference and samples.

Please visit our [codepen for more mapp.ui.Dataview() for tables](https://codepen.io/dbauszus-glx/pen/zYpeKbj).

If the selectable flag is set on the table a rowClick event will be added to the Tabulator instance. The event method uses the row data `id` and the `dataview.layer` to [get a location from the layer host](https://github.com/GEOLYTIX/xyz/wiki/MAPP#get). A dataview.rowSelect() method will short circuit this event. The rowSelect() callback will receive the event `e` and `row` as arguments.

If assigned to the dataview object the **setDataCallback()** method will execute the dataview.setData() method; After the [Tabulator.setData()](http://tabulator.info/docs/5.1/update) method.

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

# [elements](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/elements/_elements.mjs)

## card

## [chkbox](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/elements/chkbox.mjs)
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
      data_id: 'data-id',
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

## [modal(params)](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/elements/modal.mjs)

The modal element is a card with its header and close button at a fixed position.

params.target must be instanceof HTMLElement.

params.content will be appended to the modal element.

Events allow to change the position of the fixed element by dragging.

The params.close() callback will be called by the close button after the model element is removed. Restoring the content in it's original position can be achieved within the close() method.

## slider

## slider_ab

# layers

## view

## listview

## [filters](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/layers/filters.mjs)

A collection of methods which return a UI card for the filter type. Supported types are:

- like/match
- numeric/integer
- in
- date/datetime
- boolean
- null

## panels

### edit

### style

### [filter](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/layers/panels/filter.mjs)

The filter panel method will iterate over all infoj entries but return null without some entries containing a field filter configuration. The dropdown is populated with the filter entries title or field. Selection of a drop down line item will create a [filter entry card](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI#filters) in the panel.

### reports

### dataviews

## styles

### categorized

### graduated

### grid

### basic

# locations

## [view()](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/listview.mjs)

## [listview()](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/listview.mjs)

The listview method decorates a target element to display location view drawers.

A proxy object will be created for mapview.locations{}. The proxy setter will assign a style to the location record from the colour defined in the locations list array.

## [infoj(location, infoj)](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/infoj.mjs)

The infoj method will iterate through a location's infoj[] entries and render the elements returned from an entry type method into the Location View grid. The infoj argument can be provided as an array of field values to filter which entries from the location.infoj array should be processed.

## [entries{}](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/_entries.mjs)

Location View entries are UI utility methods that create interface elements to be rendered into the location view from entries and their values in the location's infoj[] array.

###  key()

### [boolean](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/boolean.mjs)

### [dataview](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/dataview.mjs)

### [date](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/date.mjs)

### [defaults](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/defaults.mjs)

Sets a default value. For `entry.defaults: 'user'` the entry value will be the `mapp.user.email` or the defined `entry.nullValue`. A location.update() query will be run if the entry value is newly assigned.

### [documents](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/documents.mjs)

### [geometry](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/geometry.mjs)

A checkbox is returned to the infoj method for an `type:geometry` entry. The geometry module assigns a show method to the entry object. The show method will be immediately called if the `display:true` flag is set.

The entry.show() method will create a geojson layer entry.L from the entry.value. The layer will be added to the entry.location.layer.Mapview and pushed into the entry.location.Layers array to be destroyed in the [entry.location.remove()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#remove--removecallbacks) function.

If not defined as an Openlayers style object entry.Style{}, the geojson feature style will be assigned from the entry.style{}, as well as the entry.location.style{} if defined.

### [images](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/images.mjs)

### [isoline](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/isoline.mjs)

### [json](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/json.mjs)

### [mvt_clone](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/mvt_clone.mjs)

### [numeric](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/numeric.mjs)

### [pin](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/pin.mjs)

### [report](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/report.mjs)

### [streetview](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/streetview.mjs)

### [tab](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/tab.mjs)

### [text](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/text.mjs)

### [textarea](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/textarea.mjs)

### [time](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/locations/entries/time.mjs)

# utils

## [Chart](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/utils/Chart.mjs)

Upon initialization the utility module will check whether Chart is assigned to the global window object and return. [Chart.js](https://github.com/chartjs) and additional plugins will be dynamically [imported from skypack](https://www.skypack.dev/view/chart.js) if not already loaded from a link in the document head.

## [Tabulator](https://github.com/GEOLYTIX/xyz/blob/main/lib/ui/utils/Tabulator.mjs)

Upon initialization the utility module will check whether Tabulator is assigned to the global window object and return. [Tabulator](https://github.com/olifolkerd/tabulator) and additional plugins will be dynamically [imported from skypack](https://www.skypack.dev/view/tabulator-tables) if not already loaded from a link in the document head.

## idleMask

## imagePreview

## resizeHandler

# Tabview

# gazetteer