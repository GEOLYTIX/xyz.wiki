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

## Hello OSM!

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

![image](https://user-images.githubusercontent.com/22201617/213173440-543101cf-3910-46d3-9613-16ad871231a5.png)

The [dotenv](https://www.npmjs.com/package/dotenv) package is installed as a dev dependency. The express.js script will look for an `.env` file and assign the environment variables from this file to the node process.

## VSCODE

Personally I work almost exclusively with [VSCODE](https://code.visualstudio.com/). You can open the cloned repository folder in VSCODE and create a launch file to customize run and debug. Chose the node.js debugger for your launch.json.

![image](https://user-images.githubusercontent.com/22201617/213176022-a0f72c31-66eb-4217-a439-727530d58435.png)

Update program to `"${workspaceFolder}/express.js"` and configure you environment variables before launching a local debug instance.

![image](https://user-images.githubusercontent.com/22201617/213176838-2f9adcff-8a7d-4b49-9b71-5118066ec695.png)

## Creating a workspace

The workspace is a JSON object which can be stored as a file in the public directory. Create a workspace.json file in the public directory and reference this file in `WORKSPACE` environment variable.

```
"WORKSPACE": "file:/public/workspace.json",
```

We add a UK locale to the workspace with just the masked extent, a starting view, and the OSM tile layer added.

```JS
{
    "locales": {
        "UK": {
            "extent": {
                "north": 65,
                "east": 9,
                "south": 45,
                "west": -17,
                "mask": true
            },
            "view": {
                "lat": 54.3,
                "lng": -4,
                "z": 6
            },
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