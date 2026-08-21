The database you love, on a serverless platform designed to help you build reliable and scalable applications faster.
Neon provides a generous free service to host spatial data in a PostGIS extended serverless database.

### 1. Registration 
* Go to this link [Neon Database Sign Up](https://console.neon.tech/realms/prod-realm/protocol/openid-connect/registrations?client_id=neon-console&redirect_uri=https%3A%2F%2Fconsole.neon.tech%2Fauth%2Fkeycloak%2Fcallback&response_type=code&scope=openid+profile+email&state=5idHqaXe3oyt_vRSl0sJBQ%3D%3D%2C%2C%2C)
* It is possible to signup using your GitHub account or Google.

### 2. Create a new project

<img width="1352" height="749" alt="image" src="https://github.com/user-attachments/assets/17aff724-56f8-4c7d-b648-a61f03679785" />

### 3. Enable PostGIS
* The PostGIS extension must be created on a new Postgres DB. 
* This is required for XYZ/MAPP to run. 
* You can install this by using this command in the Neon dashboard SQL Editor `create extension postgis;`
<img width="1365" height="549" alt="image" src="https://github.com/user-attachments/assets/3b74f2d7-4045-47a3-8744-889fa04b2ad8" />

### 4. Create a new table with spatial index
* We can now run SQL to create a new table for spatial data with an GIST index.
* The new table should have a serial id field which allows us to add new location geometries through the Mapp API.
* This ensures that every new location added via Mapp will have a unique ID for selection.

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

* More fields can be added later to the table with following SQL statement.
```SQL
ALTER TABLE locations ADD COLUMN number_field NUMERIC;
```

### 5. Connecting XYZ to the database
* XYZ can connect to the database by adding the database connection string as an environment variable.
* The variable should be named DBS_*. Where * represents the value of the dbs property. 
* A layer with the `dbs: "NEON"` property will require the DBS_NEON environment variable to connect to the table defined in the layer properties.
* You can find the connection details in the Dashboard > Connect to your database 
<img width="1341" height="657" alt="image" src="https://github.com/user-attachments/assets/24458d17-4095-43ce-85c0-d8059fef17ca" />

* You can copy the connection string into your `.env` file as "DBS_NEON"
* <b>Note that you do not need `psql '` at the start - the connection string should begin with `"postgresql://"`.
``` bash
DBS_NEON="connection_string"
```
<img width="432" height="133" alt="image" src="https://github.com/user-attachments/assets/be648bd9-7c0d-49c7-98a7-a69f117b252f" />

> [!IMPORTANT]
> As of v5 an `.env` file is only read when the process is launched through [Varlock](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#varlock), eg. with the `pnpm dev` script. Any variable which is not declared in the `.env.schema` is unavailable to the process, so the connection must be declared in the schema as well.
>
> ```
> # @sensitive=true
> DBS_NEON=
> ```
>
> A launch configuration which starts `apps/xyz/server.js` as program does not read the `.env` file at all. Provide the connection in the launch `env{}` block instead.


### 6. Add a new layer to the workspace
* We can now add a layer for the newly created table to the workspace.
* The layer.json can be added as a template that is loaded from a source or directly into the `locale.layers{}` object.
* A user will be able to create new locations by drawing a polygon geometry in the mapview. 
* A user will be able to edit the name field value on a selected location.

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
      "field": "geom",
      "fieldfx": "ST_asGeoJSON(geom)",
      "edit": true
    },
    {
      "type": "pin",
      "label": "ST_PointOnSurface",
      "field": "pin",
      "fieldfx": "ARRAY[ST_X(ST_PointOnSurface(geom)),ST_Y(ST_PointOnSurface(geom))]"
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

### 7. Adding new fields and fixing the warning
* We added a notes field to the database that is not yet included in the `infoj`[] so cannot be seen by the user. 
* Let's add this to the `infoj` as another `object` at the bottom. 
``` json
   {
      "title": "Notes",
      "field": "notes",
      "inline": true,
      "edit": true
    }
```
* You will notice in the console that you see a warning.
<img width="586" height="18" alt="image" src="https://github.com/user-attachments/assets/d12a6e11-de30-45ac-93be-00f586e1d907" />

* To fix this we need to add a `style.default`. 
* You can use any default `fillColor` and `strokeColor` you wish!
``` json
"style": {
 "default": {
   "fillColor": "#d57120",
   "strokeColor": "#d57120"
 }
},
```

