MAPP is a library for web mapping applications build around the Openlayers map component.

The MAPP [Client] API is an interface for the XYZ [Host] API. The built JS module library must be loaded together with it's associated CSS file in the document head of an [**Application View**](https://github.com/GEOLYTIX/xyz/wiki/Application-Views).

It is recommended to defer load the OpenLayers library distribution from a CDN [eg. jsdelivr] prior to loading the MAPP library.

```html
<script
  src="https://cdn.jsdelivr.net/npm/ol@v10.8.0/dist/ol.js"
  integrity="sha384-MW7s77hf0z6FJ3pLxOJ3STIrnMERs4FRQEDpqDrHpJX1mG0qr5Zd9glUb5XC4dA0"
  crossorigin="anonymous"
></script>
<link rel="stylesheet" href="{{dir}}/public/css/mapp.css" />
<script type="module" src="{{dir}}/public/js/lib/mapp.js" defer></script>
```

The library is built with [Vite](https://vite.dev) as of v5. The `pnpm build` script emits `mapp.js`, `ui.js`, their source maps, and a shared content hashed chunk into the `public/js/lib` directory which is cleared on every build. The bundles are committed to the repository; any asset pipeline must ship the whole directory.

Detailed [documentation](https://github.com/GEOLYTIX/xyz/blob/main/DOCUMENTATION.md) of the MAPP API modules is provided as JS-DOC pages built directly from the `apps/mapp/lib` source directory. The CSS sources and fonts are co-located in `apps/mapp/css`.

The JS-DOC pages are hosted as GitHub Pages from the XYZ repository:

https://geolytix.github.io/xyz/mapp

The MAPP module is written as vanilla javascript and does not support type script classes. Types are defined as globals with JS-DOC.

> [!NOTE]
> The MAPP library and browser test suites [`tests/lib` and `tests/browser`] were removed with the v5 monorepo split and have no replacement yet.

## API
The [MAPP Library module](https://geolytix.github.io/xyz/mapp/module-mapp.html) assigns the mapp object to self [the global document window]. The module will check whether the OpenLayers library has already been assigned to the window. Otherwise the module append a script tag element for the OL library to the document head.

### Mapview
The Openlayers Mapview is the primary user interface oof the Mapp library. JSON configuration from the workspace can be used control the styling of features in the mapview. Mapview interactions abstract Openlayer methods to highlight and request location data from features, or generate new locations by drawing features in the Mapview.

### Locale
The locale is a JSON configuration of the Mapview extent, plugins, and layers to be loaded.

### Layer/Feature
The MAPP API abstracts methods to add layers to the mapview, toggle the layer display status and control the styling applied to the layer features. A layer is defined as a JSON object in the workspace locale used to decorate the Mapview.

### Location
The XYZ get location query template returns an array of field values as defined by the JSON layer infoj array defined in the XYZ workspace. The MAPP API creates a functional object for the location with methods to update the location at rest with changed values in the infoj entries array.