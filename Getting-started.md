# On Local

Git and Node.js must be installed on your locale to get started.

## Clone the repository

You will only require the main branch unless you want to dig into the XYZ development legacy.

```console
git clone https://github.com/GEOLYTIX/xyz --branch main --single-branch xyz-main
```

## Install node modules

Step into the repository root and run the npm install command to install all node module dependencies.

```console
npm install
```

## Build the library

The mapp and ui library must be build. Esbuild will be installed from npm in the previous step. The build script is defined as _build in the package.json and can be executed with npm.

```console
npm run _build
```

## Build documentation

The XYZ/Mapp API [documentation](https://github.com/GEOLYTIX/xyz/blob/main/DOCUMENTATION.md) can be build from the JSDoc definitions in the script.

```console
npm run generate-docs
```

## No accessible layers in locale!

[Express.js](https://expressjs.com/) will be installed by npm as a development dependency. You can now run a zero config instance by loading the express.js script in your node runtime.

```console
node express.js
```

The default port is 3000. You can access the mapp interface in your browser on `localhost:3000`.



You can prefix the node runtime command with environment variables like so.

```console
PORT=3001 DIR="/hello" TITLE="Hello OSM!" node express.js
```

The test instance is now accessible on `localhost:3001/hello`. The `TITLE` environment variable value will provided to the application view.


## VSCODE

You can open the cloned repository folder in [VSCODE](https://code.visualstudio.com/) and create a launch file to customize run and debug. Chose the node.js debugger for your launch.json.

Update program to `"${workspaceFolder}/express.js"` and configure you environment variables before launching a local debug instance.

## Creating a workspace

The workspace is a JSON object which can be stored as a file in the public directory. Create a workspace.json file in the public directory and reference this file in `WORKSPACE` environment variable.

```
"WORKSPACE": "file:/public/workspace.json"
```

We add a UK locale to the workspace with just the masked extent, a starting view, and the OSM tile layer added.

```JS
{
  "locale": {
    "view": {
      "lat": 42.215,
      "lng": 20.734,
      "z": 12
    },
    "minZoom": 9,
    "maxZoom": 18,
    "extent": {
      "north": 43.4,
      "east": 22,
      "south": 41.7,
      "west": 19.8,
      "mask": true
    },
    "locator": true,
    "layers": {
      "OSM": {
        "display": true,
        "format": "tiles",
        "URI": "https://{a-c}.tile.openstreetmap.org/{z}/{x}/{y}.png",
        "attribution": {
          "© OpenStreetMap": "http://www.openstreetmap.org/copyright"
        }
      }
    }
  }
}
```

## bit.io

We recommend bit.io to get started with Postgis in the cloud. Bit.io currently offers a free tier with 3 databases with 3GB storage. Databases can either be private or public. You are welcome to use [my public test database](https://bit.io/dbauszus/geolytix) to have a look at some of the sample datasets for XYZ/MAPP.

You will need to create the Postgis extensin to enable spatial features.

```SQL
CREATE EXTENSION POSTGIS;
```

In order to connect to the database from the XYZ host you will need to copy the connection string from the connection tab.

Add `?sslmode=require` to the connection string and add the string as a DBS_* connection to the environment variables like so:

The password has been replaced with ***

```
DBS_BIT: "postgresql://dbauszus:***@db.bit.io:5432/dbauszus/mapp?sslmode=require"
```

## Adding an empty editable dataset

```sql
CREATE TABLE IF NOT EXISTS scratch
(
   id SERIAL,
   char_field character varying,
   textarea text,
   numeric_field numeric,
   integer_field integer,
   json_field json,
   bool_field boolean,
   datetime_integer integer,
   images text[] DEFAULT '{}'::text[],
   documents text[] DEFAULT '{}'::text[],
   geom_3857 geometry
);

CREATE INDEX IF NOT EXISTS scratch_geom_3857
   ON scratch USING gist (geom_3857);
```

## Deploy your instance to Vercel

https://github.com/GEOLYTIX/xyz/wiki/VERCEL

## Providing a login

https://github.com/GEOLYTIX/xyz/wiki/Security#acl

```sql
update acl_demeter set approved = true where email = 'dennis.bauszus@geolytix.co.uk';
update acl_demeter set admin = true where email = 'dennis.bauszus@geolytix.co.uk';
```