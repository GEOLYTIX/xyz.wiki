The database you love, on a serverless platform designed to help you build reliable and scalable applications faster.

Neon provides a generous free service to host spatial data in a PostGIS extended serverless database.

It is possible to signup with either Github or Google SSO.

The PostGIS extension must be created on a new Postgres DB by runing this command in the Neon dashboard SQL Editor: `create extension postgis;`

## Create a table with spatial index

We can now run SQL to create a new table for spatial data with an GIST index.

The new table should have a seriel id field which allows us to add new location geometries through the Mapp API.

```SQL
create table locations (
  id serial not null primary key,
  geom geometry,
  name varchar,
  notes text
);

CREATE INDEX locations_geom
  ON locations
  USING GIST (geom);
```

More fields can be added later to the table with following SQL statement.
```SQL
# Adds the images array field to the locations table schema.
ALTER TABLE locations ADD COLUMN images text[] DEFAULT '{}'::text[];
```

## Connect to the database

XYZ can connect to the database by adding the database connection string from the Neon dashboard Connect dialog as an environment variable.

The variable should be named DBS_* whereas * represents the value of the dbs property. A layer with the `dbs: "NEON"` property will require the DBS_NEON environment variable to connect to the table defined in the layer properties.

<img width="725" height="556" alt="image" src="https://github.com/user-attachments/assets/2c0d2bb6-fe13-45ef-aaba-46d86b938a2a" />

## Add layer to the workspace

We can now add a layer for the newly created table to the workspace.

The layer.json can be added as a template or directly into the locale.layers{} object.

A user will be able to create new locations by drawing a polygon geometry in the mapview. A user will be able to edit the name field value on a selected location.

```json
"locations": {
  "format": "geojson",
  "dbs": "NEON",
  "table": "locations",
  "srid": "4326",
  "geom": "geom",
  "qID": "id",
  "draw": {
    "polygon": true
  },
  "infoj": [
    {
      "type": "geometry",
      "display": true,
      "field": "geom_3857",
      "fieldfx": "ST_asGeoJSON(geom_3857)",
      "edit": true
    },
    {
      "type": "pin",
      "label": "ST_PointOnSurface",
      "field": "pin",
      "fieldfx": "ARRAY[ST_X(ST_PointOnSurface(geom_3857)),ST_Y(ST_PointOnSurface(geom_3857))]"
    },
    {
      "title": "ID",
      "field": "id",
      "inline": true
    },
    {
      "title": "Name",
      "field": "name",
      "inline": true,
      "edit": true
    }
  ]
}
```
