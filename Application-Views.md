MAPP application views are web pages consisting of markup, script, the Openlayers, and MAPP libraries. Application view may be designed as reports or dashboards.

Application views may be stored as templates allowing access through the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#viewtemplate).

## Markup

The XYZ API uses minimalist markup templating. Parameter in double braces will be substituted if matched or removed before the HTML response is sent.

```html
<!DOCTYPE html>
<html lang="{{language}}">
```

### Head

[data-* attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/data-*) can be assigned to the document `<head>`. The data-user attribute value can be accessed from script like so: `document.head.dataset.user`

The `{{title}}` parameter will be substituted with the value from the title environment variable used to initialise the XYZ node process.

The `{{dir}}` parameter will be substituted with the value from the dir environment variable which defines the URL root path for the XYZ API.

The Openlayers library is not bundled with, and must be referenced prior to loading the MAPP library and script.

Both the MAPP and MAPP.UI libraries have their own stylesheets which must be referenced in the document head.

Additional styles can defined in a style block in the document head. Because [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself); These should only be styles which are used in a specific application view context and are not required by other HTML templates.

```html
<head
  data-dir="{{dir}}" 
  data-user="{{user}}" 
  data-login="{{login}}" 
  data-locale="{{locale}}">

  <title>{{title}}</title>

  <link rel="icon" type="image/x-icon" href="{{dir}}/icons/favicon.ico" />
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  
  <script src="https://cdn.jsdelivr.net/gh/openlayers/openlayers.github.io@master/en/v6.12.0/build/ol.js" defer></script>

  <!-- Load XYZ / MAPP stylesheet and library. -->
  <link rel="stylesheet" href="{{dir}}/css/mapp.css" />
  <link rel="stylesheet" href="{{dir}}/css/ui.css" />

  <script type="module" src="{{dir}}/js/lib/mapp.js" defer></script>
  <script type="module" src="{{dir}}/js/lib/ui.js" defer></script>

  <script src="{{dir}}/views/_default.js" defer></script>
  <style>

    html {
      height: 100%;
    }

  </style>
</head>
```

### Body

Most elements can and will be generated with [µhtml](https://github.com/WebReflection/uhtml) methods which are bundled as MAPP.utils. The `.map-container` element is the target for a [Mapview](https://github.com/GEOLYTIX/xyz/wiki/MAPP#mapviewmapview) with an Openlayers Map. We believe in giving proper attribution to all data and code and put an `.attribution-links` div inside the mapview to display attribution for code libraries used, and data sources displayed.

```html
<body>

  <div id="Map" class="map-container">
    <div class="attribution-links"></div>
  </div>

</body>
```

## Script

MAPP script may be referenced as a script file in the document head or in a script block after the document body. The script should be executed once the document window has loaded. The MAPP library requires an ES6+ Javascript environment and makes use of promises throughout. Personal preferance is for an async/await script structure as it improves the readability of the code.

We recommend to assign the application host path as a data attribute to the document head if indeed a an URL path is used to extent the application domain. It is also valid to hardcode the host domain and path. The host is relative and only the `dir` value is required if the view is accessed through the View API.

### URL Hooks

Any URL parameter are stored as key/values in the _mapp.hooks.current_ object once the Mapp library is assigned to the document window. This allows us to define the map viewport, which layers to load from which locale, and which locations to select in the application view script.

### Locale

A locale must be loaded prior to initiating the mapview object.

A list of locales can be requested from the [Workspace API /locales](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#locales).
e.g. [https://geolytix.dev/latest/api/workspace/locales](https://geolytix.dev/latest/api/workspace/locales)

The locale JSON can be requested from the [Workspace API /locale](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#locale).
e.g. [https://geolytix.dev/latest/api/workspace/locale?locale=UK](https://geolytix.dev/latest/api/workspace/locale?locale=UK)

### Mapview

The [mapp.Mapview](https://github.com/GEOLYTIX/xyz/wiki/MAPP#mapviewmapview) decorator will create an Openlayers Map object in the defined target element.

```js
const mapview = mapp.Mapview({
 host: host,
 target: 'Map',
 locale: locale,
 attribution: {
  target: document.querySelector('#Map > .attribution-links'),
  links: {
   [`XYZ v${mapp.version}`]: "https://geolytix.github.io/xyz",
   Openlayers: "https://openlayers.org",
  },
 }
})
```

The view of a mapview.Map may already be set in the locale used to decorate the mapview object. After initialisation it is possible to set the view directly by either defining the view's zoom or centre. The centre must be defined as coordinates in the mapview's projection which is 3857 by default. It may be necessary to transform geographic coordinates to cartographic with [_ol.proj.transform_](https://openlayers.org/en/latest/apidoc/module-ol_proj.html#.transform). A mapview.map view can also be fitted to an extent from a vector source.

```js
// Set zoom...
mapview.Map.getView().setZoom(12)

// and centre.
mapview.Map.getView().setCenter(ol.proj.transform([51.5263,-0.1802],'EPSG:4326','EPSG:3857'))

// Set view from extent.
mapview.fitView(vectorSource.getExtent())
```

### Layers

The locale JSON contains an array of layer keys. The layer JSON for an individual layer can be requested from the [Workspace API /layer](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#layer)
e.g. [https://geolytix.dev/latest/api/workspace/layer?locale=UK&layer=scratch](https://geolytix.dev/latest/api/workspace/layer?locale=UK&layer=scratch)

The [xhr](https://github.com/GEOLYTIX/xyz/wiki/MAPP#xhr) util maybe used to request the layer JSON from the Workspace API.

The [promiseAll](https://github.com/GEOLYTIX/xyz/wiki/MAPP#promiseall) util maybe used to resolve an array of xhr requests for layer JSON.

A single (or an array of) JSON layer maybe passed to the [mapview.addLayer()](https://github.com/GEOLYTIX/xyz/wiki/MAPP#addlayerlayers) method which will decorate the layer objects and assign the layer to the [mapview.layers](https://github.com/GEOLYTIX/xyz/wiki/MAPP#layers) object.

```js
const layers = await mapp
 .utils.promiseAll(locale.layers.map(layer => mapp
  .utils.xhr(`${host}/api/workspace/layer?locale=${locale.key}&layer=${layer}`)))

await mapview.addLayer(layers)
```

### Locations

The _mapp.location.get_ requires a decorated layer object and a location id to retrieve the associated data from the Location API and decorate the location object. The decorated location is assigned to the _mapview.locations_ object of the location layer's mapview.

```js
const location = await mapp.location.get({
 layer: locationMap.layers['sites'],
 id: mapp.hooks.current.id
})
```

It is possible to get a location for each hook in current.locations. A location hook is constructed from the layer key and the location id seperated by an exclamation mark.

```js
mapp.hooks.current.locations.forEach((_hook) => {
 const hook = _hook.split("!")

 mapp.location.get({
  layer: mapview.layers[decodeURIComponent(hook[0])],
  id: hook[1],
 })
})
```

A grid view of a location's infoj entries may be created with the _locations.info_ UI utility.

```js
let locationview = mapp.ui.locations.infoj(location)
```

### Dataviews
tbc

### Tabviews
tbc

### Plugins

The loadPlugins utility tool may be used to load plugins from an array of ressource links. The default script will load all plugins which are defined in the current locale.

```js
await mapp.utils.loadPlugins(locale.plugins);
```

## _default
tbc