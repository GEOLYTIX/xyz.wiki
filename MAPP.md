# MAPP

MAPP is a library for web mapping applications build around the Openlayers map component.

The MAPP [Client] API is an interface for the XYZ [Host] API. The built JS module library must be loaded together with it's associated CSS file in the document head of an [**Application View**](https://github.com/GEOLYTIX/xyz/wiki/Application-Views).

It is recommended to defer load the OpenLayers library distribution from a CDN [eg. jsdelivr] prior to loading the MAPP library.

```html
<script src="https://cdn.jsdelivr.net/npm/ol@v10.2.1/dist/ol.js" defer></script>
<link rel="stylesheet" href="{{dir}}/public/css/mapp.css" />
<script type="module" src="{{dir}}/public/js/lib/mapp.js" defer></script>
```

Detailed [documentation](https://github.com/GEOLYTIX/xyz/blob/main/DOCUMENTATION.md) of the MAPP API modules is provided as JS-DOC pages built directly from the /lib source directory.

The JS-DOC pages are hosted as GitHub Pages from the XYZ repository:

https://geolytix.github.io/xyz/mapp

The MAPP module is written as vanilla javascript and does not support type script classes. Types are defined as globals with JS-DOC.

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