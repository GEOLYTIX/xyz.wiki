MAPP application views are web pages consisting of markup, script, the Openlayers, and MAPP libraries.

Application views may be stored as templates allowing access through the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#viewtemplate).

## Markup

The XYZ API uses minimalist markup templating. Parameter in double braces will be substituted if matched or removed before the HTML response is sent.

```html
<!DOCTYPE html>
<html lang="{{language}}">
</html>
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
