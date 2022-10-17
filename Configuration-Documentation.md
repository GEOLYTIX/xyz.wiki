The JSON workspace defines which templates and locales are available to the XYZ host and Mapp library.

# Templates

Templates can be views, layers, queries, or modules. Templates are available to the XYZ API and will only be referenced by Mapp methods.

A template can be defined as template string key-value or loaded from a text file defined as src key-value. The src key-value may reference a local file a private cloudfront ressource, or any public URL.

## Views

Application views are html templates available to the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ---API#viewtemplate)

e.g. https://geolytix.dev/latest/view/embedded

```js
"embedded": {
 "src": "file:public/views/embedded.html"
}
```

## Layer

Layer templates allow for the same layer to be used in multiple locales without the need to duplicate the layer JSON. The XYZ host will assign the layer JSON template to the layer JSON if referenced as layer.template key-value. Partials can be defined in the layer.templates[] array. Partials will be merged with the layer JSON instead of using Object.assign().