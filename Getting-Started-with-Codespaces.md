This guide allows users to get started using XYZ/MAPP right here in the browser. You will need a GitHub account only for this starter excercise.

While you are able to create a codespace on the public XYZ repository we highlighy recommend to create a fork of the repository.

The Fork menu is suitable located right between the Watch 👁️ and Star ⭐. Please give us a quick boost while you are at it. 😉🙏

Alternatively you can create a fork from the GitHub repository URL: https://github.com/GEOLYTIX/xyz/fork

<img width="695" height="178" alt="image" src="https://github.com/user-attachments/assets/d0b6e39d-5549-4990-b6f6-f90032cd7113" />

***

### Create a new fork

You will only need the main branch for this excercise.

<img width="1002" height="510" alt="image" src="https://github.com/user-attachments/assets/a57a53e1-ffde-4bf6-983e-fb4bc7496d3c" />

***

### Create codespace on main

<img width="924" height="470" alt="image" src="https://github.com/user-attachments/assets/c4e7594e-2abc-4660-b117-4f881cabe2f2" />

***

### Initital codespace setup

A free, lightweight Visual Studio Code will open in a new tab your in the browser. Please consult the GitHub Codespaces documentation for features and pricing.

XYZ requires Node 22+. You can check the current version by typing `node -v` in the terminal command line.

If required you can upgrade the node version with the node version manager `nvm install -lts`.

We install pmpm globally `npm install pnpm -g`.

Then we delete the existing node_modules directory, permanently, and reinstall our dependencies with `pnpm install`.

With the initital setup complete we can build the mapp library by executing the build script with `pnpm _build`. This step only needs to repeated if you tend to modify the mapp library or fetch a release on the main branch.

***

### Create a workspace

Let's create a `workspace.json` file in the public directory. The [workspace](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Configuration)  is a JSON document which defines templates, locales, and layers with their properties. We start with this JSON object as content for our workspace.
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

***

### Set the environment

We most tell the process environment the location of the workspace. Create a `.env` file in the root of your repository fork and add the WORKSPACE enviroment variable `WORKSPACE="file:/public/workspace.json"`.

<img width="1234" height="355" alt="image" src="https://github.com/user-attachments/assets/7a33dbb7-5508-428a-8a54-51cd2e0cfbb9" />

***

### Launch

Create a new node launch.json in the Run and Debug [Ctrl+Shift+D] menu. You will need to change the program to `express.js`.

<img width="1230" height="466" alt="image" src="https://github.com/user-attachments/assets/1b36a3ea-8e76-4205-853f-74a60aafafb7" />

The express app will now run the XYZ api with your workspace.

You can find the port on which your application runs in the ports tab. Here you can make the port public if you like to open the application on your phone for testing.

<img width="1396" height="387" alt="image" src="https://github.com/user-attachments/assets/b9109ea7-973f-4934-825e-d75953ebff60" />

Opening the codespace port you should see the default Mapp view with an OSM layer displayed.

<img width="1003" height="835" alt="image" src="https://github.com/user-attachments/assets/4588d220-9655-47b3-be1e-17ba4ccae253" />

***

[Let's deploy your application to Vercel](https://github.com/GEOLYTIX/xyz/wiki/VERCEL)

***

[Add a Neon Postgis layer to the workspace](https://github.com/GEOLYTIX/xyz/wiki/Neon-Serverless-Postgres)