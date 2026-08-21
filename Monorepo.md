The XYZ repository is a [pnpm](https://pnpm.io) workspace monorepo driven by [Turborepo](https://turborepo.com) as of v5. Everything previously lived in one flat package with the frontend in `lib/`, the backend in `api/` and `mod/`, and a single root `express.js` entry point.

The repository documents `SETUP.md`, `DEPLOYMENT.md`, `TESTING.md`, and `DEVELOPING.md` are the reference for the tooling. This page summarises the layout for configurators and developers migrating a fork.

## Applications

| Package | Directory | Description |
| --- | --- | --- |
| `@geolytix/mapp` | `apps/mapp` | The [MAPP](https://github.com/GEOLYTIX/xyz/wiki/MAPP) and [MAPP.UI](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI) frontend library sources and the Vite build. |
| `@geolytix/xyz-app` | `apps/xyz` | The [XYZ](https://github.com/GEOLYTIX/xyz/wiki/XYZ) API, its Express router, and the server entry point. |
| `@geolytix/xyz-auth-app` | `apps/auth` | A template application for [custom authentication providers](https://github.com/GEOLYTIX/xyz/wiki/Custom-Authentication). |
| `@geolytix/xyz-saml-app` | `apps/saml` | The optional [SAML](https://github.com/GEOLYTIX/xyz/wiki/Security#saml-sso) routes and server. |

Each application carries its own README with the app specific commands and routes.

The `@geolytix/xyz-app` package exposes only `./router`, `./server`, and `./mod/*`. **There is no default export and the v4 `keyVerification()` method no longer exists.**

## Migrating a fork

* The server entry point moved from the root `express.js` to `apps/xyz/server.js`. Every import path has changed.
* Workspace and launch configurations which hold `file:` references must be rewritten. Paths resolve from [XYZ_CWD](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#xyz_cwd) which defaults to the monorepo root, so the `../../` prefixes must be removed.
* Configuration is managed by [Varlock](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#varlock) instead of `dotenv`. A plain `node apps/xyz/server.js` reads no `.env` file.
* Cookies default to `Secure; HttpOnly; SameSite=Strict`. A deployment which serves plain HTTP must set [COOKIE_PROPS](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#cookie_props).
* Endpoint modules must assign the validated params themselves with `Object.assign(req.params, req._params)`.
* A host which composes workspaces directly must pass a user object rather than a roles array to `composeObj`.
* The MAPP library and browser test suites [`tests/lib` and `tests/browser`] were removed in the split and have no replacement yet.

## Dependencies

All third party dependencies resolve through the `catalog:` section of the `pnpm-workspace.yaml` so a version is declared once for the whole workspace. Local packages reference each other as `workspace:*`.

The `version` field was removed from every app manifest. The root `package.json` is the single source of truth for the version of the monorepo.

```console
pnpm install
```

## Scripts

The turbo tasks are defined in the `turbo.json` and executed from the repository root.

| Script | Description |
| --- | --- |
| `pnpm dev` | Runs the XYZ app dev server through Varlock. |
| `pnpm dev:auth` | Runs the auth template app. |
| `pnpm dev:saml` | Runs the SAML app. |
| `pnpm build` | Builds every app. `--filter=@geolytix/mapp` builds the library only. |
| `pnpm test` | Runs the Vitest suites. `pnpm test:xyz` and `pnpm test:saml` filter by app. |
| `pnpm generate-docs` | Builds the JSDoc pages into the `docs` directory. |
| `pnpm workspace:cache` | Resolves the workspace with every src inlined into a single JSON document. |
| `pnpm freeze-env` | Freezes the environment into an encrypted `.varlock.blob`. |
| `pnpm deploy:vercel` | Freezes, uploads the key, and deploys to [Vercel](https://github.com/GEOLYTIX/xyz/wiki/VERCEL). |
| `pnpm push-env` | Uploads an env file to the Vercel project environment. |

## Built library files

The built `public/js/lib/mapp.js` and `public/js/lib/ui.js` bundles, their source maps, and the shared content hashed chunk are committed to the repository. A fresh clone is deployable without a build step. The Vite build clears the directory on every run, so an asset pipeline must ship all of it.

## Tests

The server side test suite runs on [Vitest](https://vitest.dev). The `vitest.config.mjs` lives in the repository root so editor extensions discover the tests, and it points at the `apps/xyz` test directories. The `apps/xyz/tests` directory is excluded from a Vercel deployment through the `.vercelignore`.

```console
pnpm test
pnpm test:xyz:coverage
```
