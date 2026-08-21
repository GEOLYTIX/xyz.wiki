# XYZ

XYZ is the node.js back end application which serves the [MAPP](https://github.com/GEOLYTIX/xyz/wiki/MAPP) client. This page outlines the structure of the application, its routes, and its API modules.

As of v5 the repository is a pnpm workspace monorepo and the XYZ application is the `@geolytix/xyz-app` package in `apps/xyz`. The [Monorepo](https://github.com/GEOLYTIX/xyz/wiki/Monorepo) wiki page provides an overview of the workspace and the other applications.

## NODE.JS APP

The Express server app is the `apps/xyz/server.js` script. The v4 root `express.js` and the `api/api.js` request handler no longer exist.

```console
node apps/xyz/server.js
```

The script creates the router, mounts it onto an Express app, disables the `x-powered-by` header, and listens on the [PORT](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#port) unless the process runs on Vercel. The app is exported as default so a serverless runtime can invoke it, and the router is exported as `xyzRouter`.

The package exposes only three entry points; `./router`, `./server`, and `./mod/*`. **There is no default package export.**

### process.env

The `mod/utils/processEnv.js` module applies the defaults for the environment and assigns the frozen `xyzEnv` object to the `globalThis`. All API modules read their configuration from the global `xyzEnv`.

The [Process Environment](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment) wiki page documents every variable.

## ROUTING

The `createRouter(middleWare)` method exported from `apps/xyz/router.js` returns an Express router. The v4 hand rolled `requestRouter` is gone; each endpoint is mounted as its own Express route.

The router applies the [rate limit](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#rate_limit--rate_limit_window) middleware, the cookie parser, and the static asset routes before the endpoints are mounted. Every route is prefixed with the [DIR](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#dir) value.

| Route | Module |
| --- | --- |
| `${DIR}/public` and `${DIR}` | static assets from the `public` directory |
| `${DIR}/docs` | static JSDoc pages from the `docs` directory |
| `${DIR}/api/provider{/:provider}` | [provider](#provider-modules) [GET, POST] |
| `${DIR}/api/sign{/:signer}` | [signer](#sign-modules) |
| `${DIR}/api/query{/:template}` | [Query API](#query-api) [GET, POST] |
| `${DIR}/api/workspace{/:key}` | [Workspace API](#workspace-api) |
| `${DIR}/api/user/login` | login [GET, POST] |
| `${DIR}/api/user/logout` | logout |
| `${DIR}/api/user/register` | register [GET, POST] |
| `${DIR}/api/user/verify` | verify |
| `${DIR}/api/user{/:method}{/:key}` | [User API](#user-api) [GET, POST] |
| `${DIR}/view{/:template}` and `${DIR}/` | [View](#view) |

### Middleware

The middleware array passed to `createRouter` is applied to each endpoint route. The default server provides three middleware modules from `apps/xyz/mod/middleware`.

* **rootRedirect** performs the DIR redirect.
* **validateRequestParams** validates the request parameters against a whitelist and assigns them to `req._params`.
* **validateRequestAuth** authenticates the request. **An authentication failure returns a 401 from the middleware before any endpoint module runs.** An unauthenticated request to a PRIVATE instance is redirected to the login page which is either the [AUTH_PATH](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#auth_path) of a [custom authentication provider](https://github.com/GEOLYTIX/xyz/wiki/Custom-Authentication) or the default `/api/user/login`.

The validated parameters arrive on `req._params`. **An endpoint module must assign them itself.**

```js
Object.assign(req.params, req._params);
```

The provider request signature verification, previously `keyVerification()`, is the `apps/auth/providerRequestSignature.js` module and is not wired into the default server. A deployment which relies on signed provider URLs must mount it in its own middleware chain.

## API

### WORKSPACE

The workspace handles any custom configuration of the XYZ host.

The workspace may assembled from remote resources.

The workspace will be cached in a process for faster access.

Information in the workspace is not sensitive but immutable.

The [Workspace Configuration](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Configuration) wiki page documents the configuration blocks of the workspace document.

### Workspace API

The Workspace API handles the assembly and caching of the workspace object. A Mapp client requesting a locale and layers as JSON will require the Workspace API to load and cache any templates defined within the locale and layer objects. Resources may be loaded from remote files. Caching the resource in the workspace object increases the performance of subsequent requests to the same template.

The `key` request param determines the method.

| Key | Description |
| --- | --- |
| `locales` | The array of locales accessible to the requesting user. |
| `locale` | The composed locale for the `locale` param. |
| `layer` | The composed layer for the `locale` and `layer` params. |
| `scopes` | The set of [templateScopes](https://github.com/GEOLYTIX/xyz/wiki/Roles-%5BWorkspace%5D) defined in the workspace. Admin only. |
| `roles` | Deprecated. Use `scopes` instead. |
| `test` | Tests the workspace sources. Admin only. |
| `compose` | The composed workspace. Admin only. |

#### Cache

The **WORKSPACE_AGE** process.env can be defined to limit how long the workspace cache is retained. In a cloud deployment it is impossible to control the individual [lambda] cloud functions spawned to support a process. A timestamp stored within each process [workspace/cache] module in combination with the **WORKSPACE_AGE** is only way to control the interval when a workspace cache is flushed. Limiting the workspace's cache age to an hour will ensure that changes to the workspace at rest are propagated to any spawned processes within an hour.

A failed workspace load is no longer cached; the workspace promise is reset so the next request retries the source.

#### Templates

The client may see a template in the workspace but can not alter the templates role restrictions or database connection.

The [Templates](https://github.com/GEOLYTIX/xyz/wiki/Templates-%5BWorkspace%5D) wiki page details how objects are composed from templates.

### Query API

The Query API module uses templates to secure interfacing with data sources. A query is requested with the template key as `template` param. The query template string is interpolated with validated parameters, and values are substituted by the database as parameterized query.

### View

The view module serves an [Application View](https://github.com/GEOLYTIX/xyz/wiki/Application-Views) template as markup. Template variables in double braces are substituted with the matching string params before the response is sent. The `default_view` template is served from the root route.

### User API

The user modules provide the `add`, `admin`, `cookie`, `delete`, `key`, `list`, `log`, `login`, `logout`, `register`, `token`, `update`, and `verify` methods. The [Security](https://github.com/GEOLYTIX/xyz/wiki/Security) wiki page details the authentication strategy, the ACL, and the user account lifecycle.

### Provider modules

The provider modules resolve a resource from an external source. The `cloudfront`, `file`, and `s3` modules are available on the `api/provider` route. The `getSrc` module resolves a workspace `src` reference through the provider matching the reference prefix; `file`, `https`, `cloudfront`, or an XYZ signer provider for a [SIGN_*](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#sign_) key. All source responses are cached in a module scope source map which is cleared when the workspace cache is rebuilt.

#### File

The file provider reads a resource from the local file system. **The path is resolved from the [XYZ_CWD](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#xyz_cwd)** which defaults to the monorepo root. A signed request is restricted to the [FILE_RESOURCES](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#file_resources) directory.

#### Cloudfront

The cloudfront provider requests a resource from a private CloudFront CDN with a signed URL. The signing key is the `*.pem` file matching the [KEY_CLOUDFRONT](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#key_cloudfront) value in the XYZ_CWD.

The mongodb provider of previous releases has been removed.

### Sign modules

The sign modules create signatures for requests to external services. The `cloudfront`, `cloudinary`, `file`, and `s3` signers are available on the `api/sign` route.
