Git and Node.js [22+] must be installed on your locale to get started.

This guide assumes that you have an IDE like Visual Studio Code installed on your local machine.

Please visit the [Get Started with Codespaces](https://github.com/GEOLYTIX/xyz/wiki/Getting-Started-with-Codespaces) wiki page to do the same exercise in the browser.

## Clone the repository

You will only require the main branch unless you want to dig into the XYZ development legacy.

```console
git clone https://github.com/GEOLYTIX/xyz --branch main --single-branch xyz-main
```

## Install node modules

As of v5 the repository is a [pnpm](https://pnpm.io) workspace [monorepo] driven by [Turborepo](https://turborepo.com). The [pnpm 10+] package manager must be installed to resolve the workspace dependencies.

```console
npm install -g pnpm
```

Step into the repository root and run the install command to install all node module dependencies for every app in the workspace.

```console
pnpm install
```

The [Monorepo](https://github.com/GEOLYTIX/xyz/wiki/Monorepo) wiki page provides an overview of the applications which make up the workspace.

## Build the library

The built `mapp` and `ui` library bundles are committed to the repository as of v5. A fresh clone is deployable as-is and **does not require a build step**.

The bundles must be rebuilt and committed after any change to the `apps/mapp` sources. The [Vite](https://vite.dev) build is defined as the `build` task in the turbo.json and can be executed for the whole workspace with pnpm.

```console
pnpm build
```

The Vite build clears the `/public/js/lib` directory on every run and emits `mapp.js`, `ui.js`, their source maps, and a shared content hashed chunk. Any asset pipeline must ship the whole directory.

Unminified bundles for browser debugging can be built for the mapp app only.

```console
NODE_ENV=DEVELOPMENT pnpm build --filter=@geolytix/mapp
```

## Build documentation

The XYZ/Mapp API [documentation](https://github.com/GEOLYTIX/xyz/blob/main/DOCUMENTATION.md) can be build from the JSDoc definitions in the script.

```console
pnpm generate-docs
```

## No accessible layers in locale!

The Express server app is the `apps/xyz/server.js` script. You can run a zero config instance by loading the script in your node runtime.

```console
node apps/xyz/server.js
```

**The `dotenv` module is no longer imported as of v5. A plain `node apps/xyz/server.js` will not read an `.env` file.** The environment must either be provided by the launch configuration [see below], the platform, or the process must be launched through [Varlock](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#varlock) with the `pnpm dev` script.

```console
pnpm dev
```

The default port is 3000. You can access the mapp interface in your browser on `localhost:3000`. However there will not be any locale or layer to display yet.

![image](https://github.com/user-attachments/assets/3911742f-797b-4689-9221-f944704c5712)

The API documentation is served from the `/docs` path once the pages have been generated into the local `/docs` directory with the `pnpm generate-docs` script.

![image](https://github.com/user-attachments/assets/93f34910-ccc0-4440-8faf-c81a6f0933f2)

## VSCODE

You can open the cloned repository folder in [VSCODE](https://code.visualstudio.com/).

### Creating a workspace

Lets create the `workspace.json` file with a locale that has an OSM tile layer.

```JS
{
  "locale": {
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

![image](https://github.com/user-attachments/assets/1ae229ed-d944-4146-bdb4-4e181d699fa9)

### Creating a launch.json

The VSCode `Run and Debug` panel provides the option to create a new node.js environment.

Set `apps/xyz/server.js` as the program to launch.

Configure a process environment [`env{}`] for your launch configuration and change the name to 'Hello OSM!'.

In the process env configure the workspace we created in the public folder, and set a title for the instance.

The workspace is a JSON object which can be stored as a file in the public directory. Create a workspace.json file in the public directory and reference this file in `WORKSPACE` environment variable.

```json
{
  "type": "node",
  "request": "launch",
  "name": "Launch with implicit env{}",
  "program": "apps/xyz/server.js",
  "env": {
    "TITLE": "Hello OSM!",
    "WORKSPACE": "file:/public/workspace.json"
  }
}
```

`file:` references are resolved from the [XYZ_CWD](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#xyz_cwd) which defaults to the monorepo root.

![image](https://github.com/user-attachments/assets/13d52f89-e144-4e44-a5ca-b8e74614df76)

A launch configuration which recognises an `.env` file in the repository root must run the dev script through the node terminal.

```json
"configurations": [
  {
    "type": "node",
    "request": "launch",
    "name": "Launch Program",
    "program": "apps/xyz/server.js",
    // server.js does not load the root .env itself. The dev script hydrates the
    // environment through `varlock run`; a direct launch has nothing to hydrate
    // from, so processEnv falls back to the launch environment. Load the root
    // .env here to provide WORKSPACE and the other non secret variables.
    "envFile": "${workspaceFolder}/.env",
    "cwd": "${workspaceFolder}"
  },
  {
    "type": "node-terminal",
    "request": "launch",
    "name": "Launch via Varlock [.env recognized]",
    "command": "pnpm --filter @geolytix/xyz-app dev",
    "cwd": "${workspaceFolder}"
  }
]
```

Once launched the mapp default view will request the locale with the OSM layer from the XYZ [local]host on port 3000.

![image](https://github.com/user-attachments/assets/5d3da5eb-cf76-4eb0-8242-13898b262789)

***

[Add a Neon Postgis layer to the workspace](https://github.com/GEOLYTIX/xyz/wiki/Neon-Serverless-Postgres)
