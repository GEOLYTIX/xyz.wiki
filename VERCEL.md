Vercel (formerly Zeit) is a cloud application company offering a fully featured CDN, edge network, and domain registry provider.

The XYZ host can be deployed as a [serverless function](https://vercel.com/docs/functions) with the [Vercel CLI](https://vercel.com/docs/cli) from the repository root on local or codespaces.

The `DEPLOYMENT.md` document in the repository root is the reference for the full deployment workflow.

The Vercel CLI is **not** a repository dependency and must be installed globally.

```bash
npm install --global vercel
```

A project can be linked with `vercel link` which writes the gitignored `.vercel/project.json`.

You must be logged in to Vercel via `vercel login`.

## Project config

A [project config](https://vercel.com/docs/project-configuration) `vercel.json` is required in the repository root. As of v5 the config builds the single monorepo entry point `apps/xyz/server.js` and routes every request to it. **The v4 `api/api.js` entry point and the rewrites for the individual XYZ endpoints are gone.**

```json
{
  "version": 2,
  "trailingSlash": false,
  "builds": [
    {
      "src": "apps/xyz/server.js",
      "use": "@vercel/node",
      "config": {
        "includeFiles": [".varlock.blob", "public/**", "resources/**"]
      }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "apps/xyz/server.js"
    }
  ]
}
```

* **No build command runs on Vercel.** The mapp and ui bundles in `public/js/lib` are committed to the repository and shipped as-is.
* The server script skips `app.listen()` when `process.env.VERCEL` is set and exports the Express app for `@vercel/node` instead.
* `@vercel/node` traces the imports from the entry point. Any file which is read from disk at runtime rather than imported must be listed in `includeFiles`. Anything matched by the `.vercelignore` [`.env*`, `*.md`, `apps/mapp`, `apps/xyz/tests`] is excluded.

### Rebuilding the library

Vercel ships whatever is committed in `public/js/lib`. The bundles must be rebuilt and committed after a change to the `apps/mapp` sources.

```bash
pnpm build --filter=@geolytix/mapp
```

The Vite build clears `public/js/lib` on every run and emits `mapp.js`, `ui.js`, their source maps, and a shared content hashed chunk. **The whole directory must be shipped.**

`node utils/version.js` stamps the bundle with the current commit SHA before building which helps to identify the framework version a deployment runs. Do not deploy the unminified `NODE_ENV=DEVELOPMENT` bundle.

### includeFiles

All folders and files in the `/public` directory are made available to the serverless function through the `includeFiles` config. Files in the `resources` directory are available to the XYZ host but are not publicly accessible.

Files read at runtime resolve from [XYZ_CWD](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#xyz_cwd).

| Variable | File read |
| --- | --- |
| `SECRET_KEY` | the path provided as value |
| `SIGN_<KEY>` | `<KEY>.pem` |
| `KEY_CLOUDFRONT` | matching `*.pem` |
| `FILE_RESOURCES` [default `resources`] | resource files |
| `WORKSPACE=file:...` | the workspace JSON |

The `*.pem` key files are gitignored and must be added to the `includeFiles` to upload from the working copy.

### Headers

Security and cache headers can be added to the project config. The browser development console will prompt an exception if a [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) directive is missing for a resource. The CSP directives below are used for GEOLYTIX hosted production deployments.

```json
"headers": [
  {
    "source": "/(.*)",
    "headers": [
      {
        "key": "Cache-Control",
        "value": "no-cache"
      },
      {
        "key": "Access-Control-Allow-Headers",
        "value": "Content-Type, Access-Control-Allow-Headers, Authorization, X-Requested-With"
      },
      {
        "key": "X-Frame-Options",
        "value": "DENY"
      },
      {
        "key": "X-Content-Type-Options",
        "value": "nosniff"
      },
      {
        "key": "X-XSS-Protection",
        "value": "1; mode=block"
      },
      {
        "key": "Content-Security-Policy",
        "value": "default-src 'self'; base-uri 'self'; object-src 'self'; connect-src 'self' geolytix.github.io *.maptiler.com *.mapbox.com www.google-analytics.com api.github.com cdn.jsdelivr.net; worker-src 'self' blob:; child-src 'self' blob:; frame-src 'self' www.google.com www.gstatic.com; form-action 'self'; style-src 'self' 'unsafe-inline' geolytix.github.io unpkg.com cdn.jsdelivr.net fonts.googleapis.com; font-src 'self' geolytix.github.io unpkg.com cdn.jsdelivr.net fonts.gstatic.com; script-src 'self' 'unsafe-inline' unpkg.com api.mapbox.com www.google.com www.gstatic.com cdn.jsdelivr.net www.google-analytics.com www.googletagmanager.com blob:; img-src 'self' geolytix.github.io *.tile.openstreetmap.org api.mapbox.com res.cloudinary.com *.global.ssl.fastly.net raw.githubusercontent.com cdn.jsdelivr.net data:; media-src 'self' res.cloudinary.com;"
      }
    ]
  }
]
```

### DIR

The `DIR` environment variable prefixes every route mounted by the XYZ router. The catch-all route in the project config requires no change; the smoke test URLs must be prefixed with the DIR value.

## Configuration

[Varlock](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#varlock) is optional on Vercel. The `processEnv` module accepts the configuration in three ways.

### vercel.json env object

The env object from the launch.json can be appended to the vercel.json to deploy an instance with the same environment variables.

```json
"env": {
  "WORKSPACE": "file:/public/workspace.json"
}
```

### Vercel project environment variables

Set the variables in the Vercel project settings and deploy. Nothing is frozen and Git integration deploys work normally. Schema validation, `gsm()` references, and log/response redaction are given up as none of that runs without a blob.

```bash
vercel env add WORKSPACE production
pnpm push-env --env=production
```

Vercel resolves environment variables at build time. A deployment must be redeployed after changing one.

### Frozen Varlock blob

The environment is resolved and validated into an encrypted `.varlock.blob` before deploying. The blob ships through `includeFiles` and the app hydrates from it at cold start, so a serverless invocation makes no Secret Manager calls.

```bash
pnpm deploy:vercel --env=production
```

The `utils/deploy-vercel.js` script generates a key, freezes the blob with it, stores the `_VARLOCK_ENV_KEY` in the target Vercel environment, and then deploys. The order matters as the key must exist before the build starts. Vercel CLI flags are passed through. `--varlock-env=<name>` is required if the Varlock environment [`APP_ENV`] differs from the Vercel target.

To keep the existing key the blob can be frozen and deployed separately.

```bash
pnpm freeze-env --env=production
vercel --prod
```

The `freeze-env` script validates the whole graph first so a missing variable or a failed `gsm()` lookup fails before the deployment.

> [!IMPORTANT]
> An encrypted blob without a `_VARLOCK_ENV_KEY` throws at startup. That is a misconfiguration rather than an opt out. The `.varlock.blob` is gitignored so a Git integration deploy can never carry one; freeze from a machine or a CI job instead.

### Pre-cached workspace

The `pnpm workspace:cache` script resolves the workspace and inlines every `src` response into a single self-contained JSON document so a deployment does not fetch remote templates on a cold start. Point the `WORKSPACE` variable at the generated file and make sure it ships. Module templates keep their `src` and are still read at runtime as their render functions can not be serialised.

## Deploy

Calling the Vercel CLI utility will require the user to login to Vercel.

<img width="926" height="187" alt="image" src="https://github.com/user-attachments/assets/65464c52-ee25-4595-b4cd-f88dd741faf0" />

You can sign up to Vercel for a free Hobby account using Google or Github SSO. Once logged in to the Vercel dashboard you can follow the link to authenticate the Vercel CLI.

<img width="624" height="498" alt="image" src="https://github.com/user-attachments/assets/332394bb-b7e0-4dd7-abd0-83e04da27e76" />

You can use the defaults for project settings. XYZ does not require a specific framework.

After the resources have been uploaded to Vercel and the deployment has been built you will be presented with a deployment URL to visit the Mapp application.

This deployment URL will change with each new deployment.

You will see the permanent project domain in the Overview tab of your Vercel project.

<img width="1243" height="599" alt="image" src="https://github.com/user-attachments/assets/07d1ec3c-6697-4c6b-b05c-e17553b3a1f0" />

The routes `/`, `/api/workspace/locale`, and `/public/js/lib/mapp.js` can be requested to smoke test a deployment.

```bash
vercel ls
vercel inspect <deployment-url>
vercel logs <deployment-url> --follow
vercel rollback
vercel promote <deployment-url>
```

### The auth and SAML apps

The `apps/auth` and `apps/saml` applications import the XYZ app and mount additional routes. Each has its own `vercel.json` with paths relative to the repository root and must therefore be deployed from the root with the local config flag.

```bash
vercel --prod --local-config=apps/saml/vercel.json
```

Each app must be deployed to its **own Vercel project** as all of the configs claim the `/(.*)` route. The SAML config also ships the certificate files which are gitignored and must be present locally at deploy time.

### .vercel

A successful deployment to Vercel will create a `.vercel` project folder in the root directory. Subsequent production deployments `vercel --force --prod` will automatically overwrite the existing deployment. The `.vercel` folder must be deleted in order to create a new or update a different deployment hosted through the Vercel platform.
