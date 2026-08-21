The MAPP.UI library expands the MAPP library to build engaging [**Application Views**](https://github.com/GEOLYTIX/xyz/wiki/Application-Views).

The MAPP.UI library and associated style sheets must be loaded after the MAPP library.

```html
<script
  src="https://cdn.jsdelivr.net/npm/ol@v10.8.0/dist/ol.js"
  integrity="sha384-MW7s77hf0z6FJ3pLxOJ3STIrnMERs4FRQEDpqDrHpJX1mG0qr5Zd9glUb5XC4dA0"
  crossorigin="anonymous"
></script>
<link rel="stylesheet" href="{{dir}}/public/css/mapp.css" />
<script type="module" src="{{dir}}/public/js/lib/mapp.js" defer></script>
<link rel="stylesheet" href="{{dir}}/public/css/ui.css" />
<script type="module" src="{{dir}}/public/js/lib/ui.js" defer></script>
```

Detailed [documentation](https://github.com/GEOLYTIX/xyz/blob/main/DOCUMENTATION.md) of the MAPP.UI API modules is provided as JS-DOC pages built directly from the `apps/mapp/lib/ui` source directory.

The JS-DOC pages are hosted as GitHub Pages from the XYZ repository:

https://geolytix.github.io/xyz/mapp

## UI Elements

UI elements are user interfaces for the MAPP API. UI elements may take the form of a location or layer view with elements to alter filter and style parameter, or to provide values for location entries to be updated in the database.
