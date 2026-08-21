This guide allows users to get started using XYZ/MAPP right here in the browser. 

### Prerequisites 
* A GitHub account (required to fork the repository and create a Codespace).
* No local setup is needed — everything runs directly in your browser using GitHub Codespaces.

### 1. Create a new fork

While you are able to create a codespace on the public XYZ repository we highly recommend to create a fork of the repository.

The Fork menu is suitable located right between the Watch 👁️ and Star ⭐. 
<br>Please give us a quick boost while you are at it. 😉🙏

Alternatively you can create a fork from the GitHub repository URL: https://github.com/GEOLYTIX/xyz/fork

<img width="695" height="178" alt="image" src="https://github.com/user-attachments/assets/d0b6e39d-5549-4990-b6f6-f90032cd7113" />

You will only need the main branch for this exercise.

<img width="1002" height="510" alt="image" src="https://github.com/user-attachments/assets/a57a53e1-ffde-4bf6-983e-fb4bc7496d3c" />

***

### 2. Create a codespace on main

Press on the Code box in the top right - then press Codespaces and Create codespace on main.  
<img width="924" height="470" alt="image" src="https://github.com/user-attachments/assets/c4e7594e-2abc-4660-b117-4f881cabe2f2" />

***
### 3. Initial codespace setup  

When your Codespace opens, a lightweight version of **Visual Studio Code** runs directly in your browser. We’ll now set up the environment for XYZ/MAPP.

Run the following commands in the terminal, one by one:

```bash
# 1. Check Node.js version (XYZ requires Node.js 22+)
node -v

# If your version is lower than 22, install the latest LTS
nvm install --lts

# Double check the version is now 22+ 
node -v

# 2. Install pnpm (package manager) globally
npm install -g pnpm

# 3. Reinstall dependencies
rm -rf node_modules
pnpm install

# 4. Build the MAPP library [optional]
# The mapp and ui bundles are committed to the repository as of v5.
# A build is only required after changing the apps/mapp sources.
pnpm build
```
### 4. Create a workspace

* Let's create a `workspace.json` file in the public directory. 
* The [workspace](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Configuration)  is a JSON document which defines templates, locales, and layers with their properties. 
* We start with this JSON object as content for our workspace.
* Here, we are simply providing an OpenStreetMap basemap as a single layer on a locale that has access to anywhere in the world. 
```json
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

### 5. Set the environment
* We must tell the process environment the location of the workspace. 
* Create a `.env` file in the root of your repository fork and add the WORKSPACE environment variable `WORKSPACE="file:/public/workspace.json"`.
* WORKSPACE is the key the application reads to locate your workspace configuration.
* The value "file:/public/workspace.json" points to a local file path inside your repository. 
* file: tells the application it’s reading from a file locally.
* /public/workspace.json is the path to the JSON file you created in the public folder, relative to the [XYZ_CWD](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#xyz_cwd) which defaults to the monorepo root.
* This allows the application to load your OpenStreetMap layer (and any other layers you add) from this configuration.

> [!IMPORTANT]
> As of v5 the `dotenv` module is no longer imported. An `.env` file is only read when the process is launched through [Varlock](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#varlock), eg. with the `pnpm dev` script or the node terminal launch configuration in the next step. A plain node program launch ignores the `.env` file and requires the variables to be provided in the launch `env{}` block.
>
> Under `varlock run` any variable which is not declared in the `.env.schema` is unavailable to the process. Copy the vanilla schema with `cp varlock/vanilla.env.schema .env.schema` and declare every additional variable [eg. a `DBS_*` connection] in it.

<img width="1234" height="355" alt="image" src="https://github.com/user-attachments/assets/7a33dbb7-5508-428a-8a54-51cd2e0cfbb9" />

### 6. Create the Launch
* On the left-hand side of the VSCode window, press the Debug button (or press [Ctrl+Shift+D]). 
* Then press - create a launch.json file, and select Node.js as the debugger.
<img width="1281" height="351" alt="image" src="https://github.com/user-attachments/assets/9bb12f5f-d56c-4065-bf63-26e2486920f3" />

* This will automatically create the launch.json file for you. 
* You will need to change the program from `"${file}"` to `"apps/xyz/server.js"`. The root `express.js` script has been replaced by the server script of the xyz app in the monorepo.
<img width="1230" height="466" alt="image" src="https://github.com/user-attachments/assets/1b36a3ea-8e76-4205-853f-74a60aafafb7" />

* A program launch does not read the `.env` file. Add a node terminal configuration to launch the dev script through Varlock instead.

```json
{
  "type": "node-terminal",
  "request": "launch",
  "name": "Launch via Varlock [.env recognized]",
  "command": "pnpm --filter @geolytix/xyz-app dev",
  "cwd": "${workspaceFolder}"
}
```

* Then start the Run and Debug to run the XYZ api with your workspace. 
* You can find the port on which your application runs in the ports tab. 
* Here you can make the port public if you like to open the application on a different browser, share with others or even open on your phone.
<img width="1396" height="387" alt="image" src="https://github.com/user-attachments/assets/b9109ea7-973f-4934-825e-d75953ebff60" />

### 7. Running the application
* Opening the codespace port you should see the default Mapp view with an OSM layer displayed.
<img width="1003" height="835" alt="image" src="https://github.com/user-attachments/assets/4588d220-9655-47b3-be1e-17ba4ccae253" />

### 8. Adding a new layer
* Next, let's add an additional layer to the workspace using the link below.
* [Add a Neon Postgis layer to the workspace](https://github.com/GEOLYTIX/xyz/wiki/Neon-Serverless-Postgres)

### 9. Configuration Time
* You've got everything set up, now its time to start playing with all the configuration options! 
* All this information can be found in the Workspace Configuration Wiki - specifically the [Layer Section](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Configuration#layer-2)

Lots of things to choose from here but a couple of ideas to get you started:
* Give the layer a clear name. 
* Set edit mode to be off by default and toggleable on. 
* Set the layer to display by default.
* Give the layer a new field called `type` and give the user only two editable options 'New' or 'Existing'. 
* Add a theme on this `type` field. 
* Add filtering to your fields in the `infoj`. 
* Have a look at some of the plugins available in the `apps/mapp/lib/plugins` folder and their documentation and add them to your MAPP.

### 10. Optional - deploying to Vercel
* We can also optionally deploy the application to Vercel, note on how to do this are written below.
* [Let's deploy your application to Vercel](https://github.com/GEOLYTIX/xyz/wiki/VERCEL)
