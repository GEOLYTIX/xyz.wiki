The XYZ Node [process](https://nodejs.org/api/process.html).[env](https://nodejs.org/api/process.html#processenv) can be configured with variables. Environment variables must be string type only.

**The process.env contains sensitive information and must be kept secret at all times.**

As of v5 the `apps/xyz/mod/utils/processEnv.js` module applies the defaults documented on this page and assigns a frozen `xyzEnv` object to the `globalThis`. XYZ API modules read their configuration from the global `xyzEnv` rather than from `process.env` directly.

### Varlock

Configuration is managed with [Varlock](https://varlock.dev) as of v5. **The `dotenv` module is no longer imported. A plain `node apps/xyz/server.js` will not read an `.env` file.** The environment must be provided by the launch configuration, the hosting platform, or the process must be launched through Varlock.

An `.env` and an `.env.schema` are required in the repository root. Both can be copied from the `varlock` directory of the repository.

```sh
cp varlock/vanilla.env .env
cp varlock/vanilla.env.schema .env.schema
```

The dev script of the xyz app runs the server through Varlock [`varlock run -- node --inspect server.js`].

```sh
pnpm dev
```

The schema types and validates every key and redacts sensitive values from the console and from HTTP responses.

* **Any key which is not declared in the `.env.schema` is unavailable to a process launched with `varlock run`.** Every new variable must be added to the env *and* the schema.
* Varlock injects a key which is declared without a value as an empty string. All defaults are therefore applied with `||=` rather than `??=`. **`COOKIE_PROPS` is the one exception and keeps `??=`** — declaring `COOKIE_PROPS` in the schema without a value means every cookie is set with no attributes at all.
* Platform variables such as `NODE_ENV`, `VERCEL`, and `XYZ_CWD` should not be declared in the schema to prevent them being overridden at runtime.
* Values can be referenced from the Google Cloud Secret Manager with `gsm()`. An example env and schema pair is provided as `varlock/gsm-adc.env`.
* Variables can be loaded and validated with `pnpm exec varlock load --compact`.
* Varlock is optional at runtime. Without a frozen `.varlock.blob` the process falls back to the environment it was started with, losing schema validation, `gsm()` references, and redaction.

The [VERCEL](https://github.com/GEOLYTIX/xyz/wiki/VERCEL) wiki page covers the frozen blob flow for serverless deployments.

### XYZ_CWD
The single reference point from which the XYZ API resolves files; `file:` workspace and template references, the `SECRET_KEY` file, `SIGN_*` wallet keys, the CloudFront signing key, and the static `public` directory.

`XYZ_CWD` defaults to the monorepo root. It must be set explicitly if the process working directory is not the repository root, as on serverless platforms.

`XYZ_CWD` should not be declared in the `.env.schema`.

### APP_ENV
The application environment as `development`, `test`, `staging`, or `production`. Static CSS and font assets are served with `Cache-Control: no-store` for an `APP_ENV=development` process which does not run on Vercel.

### TITLE
The TITLE variable is passed by the [View API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#view) as title param to the view template. The TITLE is also used as name for the user cookie set as response header. TITLE defaults to 'GEOLYTIX | XYZ'.

### DIR
DIR is the path which extends the domain for all requests. Run locally with a DIR value '/latest' the XYZ API would be accessible on **localhost:3000/latest/api/***. The DIR default is an empty string.

The DIR value is normalised; a leading `/` is added and a trailing `/` is removed.

### AUTH_PATH
The path of a [custom authentication provider](https://github.com/GEOLYTIX/xyz/wiki/Custom-Authentication). The `validateRequestAuth` middleware will redirect an unauthenticated request to `${DIR}${AUTH_PATH}/login` instead of the default `${DIR}/api/user/login`. The value is provided to view templates as `{{authPath}}` param to render the login and logout links.

Like the DIR value the AUTH_PATH is normalised with a leading and without a trailing slash.

```json
"AUTH_PATH": "/custom"
```

### PORT
The PORT on which the express app listens for requests. The default PORT is 3000. The server script does not listen on a port when `process.env.VERCEL` is set.

### ALIAS
The host domain to be used by the reqHost utility module in place of the request host header. Required for a host behind a proxy which must construct absolute URLs [eg. for links in emails] for a different domain.

### COOKIE_PROPS
The attributes appended to every cookie set by `apps/xyz`, `apps/auth`, and `apps/saml`.

The default is `Secure; HttpOnly; SameSite=Strict; Path=${DIR || '/'}`.

**A deployment which serves plain HTTP must set COOKIE_PROPS explicitly to drop the `Secure` attribute.** The variable must not be declared without a value in the `.env.schema`; Varlock injects the empty string, the default does not apply, and every cookie is set with no attributes at all.

```json
"COOKIE_PROPS": "HttpOnly; SameSite=Strict; Path=/"
```

All cookie revocation paths set `NAME=null; Max-Age=0` with the same attributes so browsers accept the removal.

### COOKIE_TTL
The Time To Live in seconds for the user cookie and the JWT it holds. Defaults to 36000 [10 hours].

### WORKSPACE
A resource locator for the [Workspace API](https://github.com/GEOLYTIX/xyz/wiki/XYZ#workspace-api).

```
WORKSPACE: "https://geolytix.github.io/xyz/public/workspaces/dev.json"
```

Any http(s) url which resolves to a JSON document without the need for authentication is valid.

```
WORKSPACE: "file:/public/workspace.json"
```

The `file:` prefix will read the document from the local file system. The path is resolved from the [XYZ_CWD](#xyz_cwd).

```
WORKSPACE: "cloudfront:dev.geolytix.io/mapp/workspace.json"
```

The `cloudfront:` prefix will request the workspace document through the CloudFront provider module.

The v5 provider modules are `file`, `https`, and `cloudfront`, plus one XYZ signer provider for each [SIGN_*](#sign_) key. **The mongodb provider has been removed.**

### WORKSPACE_AGE
The time in milliseconds before the workspace cache will be retired from the Workspace API cache. Defaults to 3600000 [1 hour].

```
WORKSPACE_AGE: 60000
```

### CUSTOM_TEMPLATES
Any default template getting assigned when the workspace is being assembled can be overriden by assigning a custom template to the same key in the templates object. A JSON file with multiple templates mapped to their respective keys can be assigned as `CUSTOM_TEMPLATES` process env variable.

```JSON
"CUSTOM_TEMPLATES": "https://geolytix.github.io/mapp/views/custom_admin_view.json"
```

### SRC_*
SRC_* wildcards are matched to request parameter or SRC_* parameter in the workspace for substitution.

SRC_DIR: "/latest" will replace any occurance of ${DIR} in the workspace.

```js
"plugins": [
 // Parameter and brackets will substituted with '/latest'
 "${DIR}/js/plugins/cluster_panel.js"
]
```

An interpolation expression in a `file:` path is matched with a single set of braces by the file provider module.

```js
// The {RESOURCES} placeholder is substituted with the SRC_RESOURCES value.
"src": "file:{RESOURCES}/templates/osm_layer.json"
```

### FILE_RESOURCES
The directory to which signed requests to the file provider are restricted. Defaults to `resources`. A signed request for a file outside the directory is rejected as unauthorized.

### PUBLIC | PRIVATE
The `PUBLIC` or `PRIVATE` value is a DBS connection string for the [Access Control List (ACL)](https://github.com/GEOLYTIX/xyz/wiki/Security#acl).

### SECRET
A `SECRET` must provided in combination with an Access Control List (ACL). The `SECRET` is used to sign and verify user cookies.

### SECRET_KEY
The name of a key file in the [XYZ_CWD](#xyz_cwd) to be read as string secret for token signatures and validation. The file content is assigned as `SECRET` and the `SECRET_ALGORITHM` defaults to `RS256` if a SECRET_KEY is provided.

### SECRET_ALGORITHM
The algorithm used to sign and validate the JWT. Defaults to `HS256`, or `RS256` with a [SECRET_KEY](#secret_key).

### USER_SESSION
A session key is stored in the user token and checked against the ACL user record on every request if the USER_SESSION variable is set. Revoking or overwriting the session key by logging in from a different device invalidates the token.

### FAILED_ATTEMPTS
The number of failed login attempts after which a user account is locked. Defaults to 3.

### APPROVAL_EXPIRY
The time in days before a newly registered account will automatically expire. The expiry date can be reset or removed in the user admin console.

### USER_DOMAINS
Comma seperated list of valid email domains for user registration.

### PASSWORD_REGEXP
Overwrites the default Regular Expression used to validate password complexity in the user/register endpoint. Defaults to `(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])^.{10,}$` if not specified.

### LEGACY_ROLES
Enables the legacy role check in which a user holding every individual role of a nested [templateScope](https://github.com/GEOLYTIX/xyz/wiki/Roles-%5BWorkspace%5D) is granted access. Without the flag the roles array must contain the joined scope string. The flag is a temporary provision for forks migrating to the v5 scopes.

### DBS_*
A collection of Postgres database connections can be defined as DBS_* environment variables. The `DBS_` prefix will be ommited from the name of the connection. A Postgres connection string must be provided as value an DBS_* env.

`?sslmode=require` must be add to a connection string which requires a secure connection.

```json
"DBS_GLX": "postgres://dbauszus-glx:***@123.456.789.000:5432/mapp",
"DBS_NEON": "postgresql://dbauszus-glx:***@ep-curly-base-242741.eu-central-1.aws.neon.tech/neondb?sslmode=require"
```

### STATEMENT_TIMEOUT
The statement timeout in milliseconds applied to the query client by the dbs utility module. A timeout defined in a query template takes precedence.

### RETRY_LIMIT
The number of retries the dbs utility module will attempt for a failed query. Defaults to 3.

### RATE_LIMIT | RATE_LIMIT_WINDOW
The [Express Rate Limit](https://www.npmjs.com/package/express-rate-limit) middleware is applied to the router. `RATE_LIMIT` is the maximum number of requests per IP within the `RATE_LIMIT_WINDOW`. The defaults are 1000 requests per 60000 milliseconds.

### KEY_CLOUDFRONT
A key is required to created signed requests for a private Cloudfront CDN. A *.pem key file must be placed in the [XYZ_CWD](#xyz_cwd). The name of the key file must match the `KEY_CLOUDFRONT` value.

### SIGN_*
A `SIGN_*` variable registers an XYZ signer provider for src references and for the `api/sign` endpoint. The wildcard becomes the reference prefix, the value is the host of the signing service.

```json
"SIGN_ASSETS": "https://assets.geolytix.io"
```

A src reference is then resolved through the signer.

```json
"src": "ASSETS:templates/osm_layer.json"
```

The processEnv module reads a `*.pem` file matching the wildcard [eg. `ASSETS.pem`] from the [XYZ_CWD](#xyz_cwd) into the `xyzEnv.WALLET` object. The WALLET is not configured directly; the private keys it holds are used by the file signer module and by the [provider request signature](https://github.com/GEOLYTIX/xyz/wiki/Custom-Authentication#provider-request-signature) verification.

### AWS_S3_CLIENT
The client configuration as URL search params for the S3 signer module.

### CLOUDINARY_URL
The [Cloudinary](https://cloudinary.com) environment variable required by the cloudinary signer module.

### TRANSPORT_EMAIL | TRANSPORT_PASSWORD
The XYZ host must be able to send emails for account verification, approval, and failed login notifications.

Mail is sent with [Resend](https://resend.com) as of v5. **The `TRANSPORT` smtps connection string and the `TRANSPORT_HOST` variable are no longer read.**

`TRANSPORT_EMAIL` is the sender address. `TRANSPORT_PASSWORD` is the Resend API key. The Resend dependency is imported dynamically only if both variables are defined.

```json
"TRANSPORT_EMAIL": "xyz@geolytix.co.uk",
"TRANSPORT_PASSWORD": "***"
```

`TRANSPORT_PORT` [587] and `TRANSPORT_TLS` [false] have defaults and rarely require configuration.

### SAML_*
The SAML variables configure the [SAML app](https://github.com/GEOLYTIX/xyz/wiki/Security#saml-sso) which runs from `apps/saml/server.js`. Certificate files are read from the `apps/saml` directory.

| Variable | Description |
| --- | --- |
| SAML_ACS | Assertion Consumer Service URL where SAML responses are received. |
| SAML_SSO | Single Sign-On URL of the Identity Provider. |
| SAML_SLO | Single Logout URL for terminating sessions. |
| SAML_ENTITY_ID | Service Provider Entity ID [your application identifier]. |
| SAML_IDP_CRT | Name of the IdP certificate file used for validation. |
| SAML_SP_CRT | Base name of the SP certificate pair files. |
| SAML_WANT_ASSERTIONS_SIGNED | Require signed assertions [true/false]. |
| SAML_AUTHN_RESPONSE_SIGNED | Require signed responses [true/false]. |
| SAML_SIGNATURE_ALGORITHM | Algorithm for signing, eg. 'sha256'. |
| SAML_IDENTIFIER_FORMAT | Format for name identifiers. |
| SAML_ACCEPTED_CLOCK_SKEW | Allowed time difference in milliseconds. |
| SAML_DISABLE_REQUESTED_AUTHN_CONTEXT | Disable the requested authentication context. |
| SAML_PROVIDER_NAME | Display name for your service. |
| SLO_CALLBACK | URL for handling logout callbacks. |

### LOGS
A comma seperated string of log keys. Every log point provides a key with the message to be logged. Only if the key is found in the split LOGS env will the message be logged.

```json
"LOGS": "query_params,query,reqhost,fetch,xyzfetch,cloudfront,mailer,workspace"
```

* **query_params**: Logs the req.params object from the query module.
* **query**: Logs the query object from the query module.
* **reqhost**: Logs the host constructed by the reqHost utility module.
* **fetch**: Logs the status and url of a https provider response.
* **xyzfetch**: Logs the duration, status, and reference of an XYZ signer provider response.
* **cloudfront**: Logs the duration, status, and url of a CloudFront provider response.
* **mailer**: Logs the transporter result from the mailer module.
* **mailer_body**: Logs the body of a mail sent by the mailer module.
* **workspace**: Logs whether the workspace has been cached and how long the process took from the workspace module.

The v4 `req`, `req-url`, `view-req-url`, `mvt`, `saml_response`, and `templates` keys are no longer emitted.

### LOGGER
By default logs are written to the stdout of the node process. Connection details can be provided in the LOGGER env to write the log messages to an external store.

#### Logflare
The `apikey` and `source` must be provided in order to send logs to Logflare.

```json
"LOGGER": "logflare:apikey=***&source=***-***-***-***-***"
```

#### Postgres
For logging to a PostgreSQL dbs a corresponding `DBS_*` env must be set.

The account for the dbs connection string must have write permission.

The table schema for logging in PostgreSQL must be like so:

```SQL
CREATE TABLE IF NOT EXISTS table_name
(
   process varchar,
   datetime bigint,
   key varchar,
   log text,
   message text
);
```

The `dbs` and `schema.table` must be provided as parameters in the LOGGER env.

```
"LOGGER": "postgresql:dbs=NEON&table=schema.table_name"
```
