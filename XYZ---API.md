# public

## workspaces

## views

## css

## js

## icons

# api

## query

## location

### new

### get

### update

### delete

## user

### admin

### register

### verify

### delete

### update

### list

### log

### key

### token

### cookie

## workspace/?key
A key is required to get a response from the workspace endpoint.

### defaults
The default key returns the defaults assigned to workspace objects.

### layer
If accessible the requested layer JSON is returned. URL params must include the locale and layer key eg. `?locale=UK&layer=OSM`

### locale
If accessible the requested locale JSON is returned. URL params must inlcude the locale key eg. `?locale=UK`

An array of layer keys accessible through the locale are returned.

### locales
Returns an array (key, name) of accessible locales in the workspace.

## layer
Returns a JSON layer from a locale. The locale and layer key are required eg. `?locale=UK&layer=OSM`

## roles
An array of roles found in the locale is returned.

## templates
Returns an array of template keys from the workspace.

### cluster

### mvt

### geojson

### grid

## provider

### cloudfront

### cloudinary

### file

# view