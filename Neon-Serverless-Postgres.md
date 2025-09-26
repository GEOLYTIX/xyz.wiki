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
