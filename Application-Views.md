MAPP application views are web pages consisting of markup, script, the Openlayers, and MAPP libraries.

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

```html
<script>

  window.onload = async () => {

    const host = document.head.dataset.dir || new String("");

    let locales

    // An array locales can be queried if the current locale is not known.
    if (!mapp.hooks.current.locale) {
      locales = await mapp.utils.xhr(`${host}/api/workspace/locales`);
    }

    // Load the current locale or the first locale from the array of available locales.
    const locale = await mapp.utils.xhr(`${host}/api/workspace/locale?locale=${mapp.hooks.current.locale || locales[0].key}`);
```

### Mapview

tbc

```js
const mapview = mapp.Mapview({
 host: host,
 target: 'Map',
 locale: locale,
 scrollWheelZoom: true,
 scalebar: 'metric',//'imperial'
 controls: [new ol.control.Zoom()],
 hooks: true,
 attribution: {
  target: document.querySelector('#Map > .attribution-links'),
  links: {
   [`XYZ v${mapp.version}`]: "https://geolytix.github.io/xyz",
   ["SHA"]: `https://github.com/GEOLYTIX/xyz/commit/${mapp.hash}`,
   Openlayers: "https://openlayers.org",
  },
 }
});
```