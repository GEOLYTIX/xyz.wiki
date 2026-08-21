# Access
Access to the XYZ Host is controlled through `process.env` variables. By default access is public. Making access implicitly `PUBLIC` by providing an Access Control List (ACL) allows user to register and login to the application with their account. This allows for elevated access privileges defined as user roles. Setting access to `PRIVATE` will require an authenticated user to access the workspace.

## Registration
The `/api/user/register` endpoint provides a default view with a registration form. An email address and password must be provided to register a new user account.

The registration endpoint stores the requesting client address. A new registration request from the same address can only be attempted after 30 seconds.

### Verification
A valid email address is required in order to verify a user account. Upon registration an email with a verification token is sent to the regsitered user email. Following the link to `/api/user/verify?key={token}` will look up the token in the ACL and flag the user record as verified. The token is provided as `key` request param; the v4 `/api/user/verify/{token}` path is no longer routed.

Failed logins will be reset when an account is verified.

An administrator may verify an account through the admin panel this will not reset failed login attempts. Administrator verification is required in the case of using an invalid email address for an user account.

### Approval
User accounts must be approved by an administrator. An email is sent to all administrator in the ACL when an account with approval is verified.

## Password Reset
Password resets are done through the registration endpoint. Registering an existing user will store the new password in the ACL and send a verification token to the user email. Following the verification link will reset failed login attempts and make the new password the active password.

No administrator or DBA has access to any encrypted passwords. Passwords can only ever be registered or reset by the user and can not be retrieved.

## Login
The login route will retrieve a user record from the ACL and check the encrypted password from the request body against the stored password. A user cookie will be set on the response header. The cookie contains a JWT with the user email and roles. The max-age of the token is configured as `COOKIE_TTL` in the process environment. Logging out on the `/api/user/logout` route will destroy the token.
Refreshing the cookie will update the user details stored in the token.

The ACL lookup, the cookie signing, and the redirect are handled by the `mod/user/redirect.js` module for every authentication provider; the built-in login, SAML, and any [custom authentication provider](https://github.com/GEOLYTIX/xyz/wiki/Custom-Authentication).

### Cookie attributes
Cookie attributes are set once in the process environment as [COOKIE_PROPS](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#cookie_props) and interpolated into every cookie set by the xyz, auth, and saml apps.

The default is `Secure; HttpOnly; SameSite=Strict; Path=${DIR || '/'}`. A deployment which serves plain HTTP must set the variable explicitly to drop the `Secure` attribute. All revocation paths set `NAME=null; Max-Age=0` with the same attributes so the browser accepts the removal.

## Failed Logins
Only a mismatch of stored and provided password is considered a failed login. A failed login counter in the ACL will increase if this occurs. The user is notified via email when a failed login attempt is made. The email contains information in regards to the client address from where the attempt originates. A user account is **locked** once the counter exceeds the `FAILED_ATTEMPTS` value which defaults to three. This will require the user to reset the password in order to receive a verification token to complete the password reset and reset the failed logins counter.

## Blocked accounts
Administrator may block a user account. A blocked user may not login, reset [or register] with the same email address.

## User expiration
An `APPROVAL_EXPIRY` in days can be set in the process environment. The login module will check the number of days since an account was approved by an administrator. The approval flag will be removed from the user record if the days exceed the `APPROVAL_EXPIRY` value.

# ACL
The Access Control List (ACL) is a table of user account records. The password is never stored as clear text.

```sql
CREATE TABLE acl_schema.acl_table (
  "_id" serial not null,
  email text not null,
  password text,
  verified boolean default false,
  approved boolean default false,
  verificationtoken text,
  approvaltoken text,
  failedattempts integer default 0,
  password_reset text,
  api text,
  approved_by text,
  access_log text[] default '{}'::text[],
  blocked boolean default false,
  roles text[] default '{}'::text[],
  admin boolean default false,
  language text default 'en',
  expires_on bigint,
  session text
);
```

# Roles and scopes
Roles determine access to workspace ressources such as templates, locales, and layers. The roles array stored in the ACL user record is signed into the user token and checked against the templateScope of every object composed by the Workspace API.

The scope logic is exported from the `mod/workspace/scopes.js` module as `checkScope`, `getScopes`, `scopesArray`, and `scopesTree` so an authorization layer does not have to reimplement the semantics. The [Roles [Workspace]](https://github.com/GEOLYTIX/xyz/wiki/Roles-%5BWorkspace%5D) wiki page details how a templateScope is composed and matched.

The set of scopes defined in a workspace can be requested from the `/api/workspace/scopes` endpoint. **The `/api/workspace/roles` endpoint is deprecated** [since v4.24] and returns the same response. The change is applied in the default admin view but must be applied in any custom admin view.

Access decisions can be delegated to an external policy store with an [authorization provider](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Authorization).

# API Keys
A user record which has API keys enabled may request a new API key on the `/api/user/key` endpoint. The returned key is stored in the ACL. Only one current key is valid for the user. The API key stores roles but can not be used for administrative access. API keys are validated on every request.

# Provider request signature
A provider may request a resource from the XYZ host with a signed URL. The signature verification was provided as `keyVerification()` in v4. **As of v5 the verification is the `apps/auth/providerRequestSignature.js` module which is not wired into the default server.** A deployment which relies on signed provider URLs must mount the module in its own middleware chain.

The module verifies the request signature with the private key held in the `xyzEnv.WALLET` for the `key_id` request param. The wallet keys are the `*.pem` files matching the [SIGN_*](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#sign_) variables.

Signed requests to the file provider are restricted to the [FILE_RESOURCES](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#file_resources) directory.

# Sessions
A session token is stored in the user token if enabled as `USER_SESSION` in the process environment.

# Authentication strategy
Any request requiring authentication is channeled through the `user/auth` module.

The auth module will check for request authorization header and will try to retrieve a user object associated with user name/password from the authorization header.

A token can be provided as parameter [eg. the API key] or will be extarcted from a relevant request cookie.

A token signature must be verified.

The session key will be checked against the ACL user record to validate current use.

Revoking or overwriting the session key by logging into a different device will invalidate the session key.

API token will always be checked against the user ACL record. Removing/revoking a token in the record will immediately invalidate the use of the token.

Token in a cookie without session key cannot be revoked. They remain valid until the token expires.

# NULL password
A user may not reset a password which is stored as NULL in the ACL. This allows to restrict user to alternative authentication methods such as SAML. 

# SAML SSO
Single Sign On (SSO) is possible via [SAML 2.0](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language).

As of v5 SAML is its own application in the monorepo. The `apps/saml/server.js` script imports the XYZ Express app and mounts the SAML routes; it is started with `pnpm dev:saml` and carries its own `vercel.json` for a serverless deployment. SAML is no longer built into the XYZ API module, so a fork must wire the routes explicitly. The `apps/saml/README.md` provides the route definitions to mount the module onto an existing app.

The [@node-saml/node-saml](https://www.npmjs.com/package/@node-saml/node-saml) library is a hard dependency of `apps/saml` only. The v4 `saml2-js` library is no longer used, and SAML packages are not deployed alongside an XYZ server which does not serve SAML.

The SAML Service Provider (SP) requires a unique entity ID defined as environment variable `SAML_ENTITY_ID`.

The SP provider requires a certificate and matching private key. The _pem_ and matching _crt_ files must be located in the `apps/saml` directory. The file name (without the file extension) must be provided as environment variable `SAML_SP_CRT`.

The SAML Assertion Consumer Service (ACS) endpoint is **/saml/acs**, e.g. [https://geolytix.dev/mapp/saml/acs](https://geolytix.dev/mapp/saml/acs). The ACS address must be defined as environment variable `SAML_ACS`.

These above settings enable the SAML metadata endpoint **/saml/metadata`, e.g. [https://geolytix.dev/mapp/saml/metadata](https://geolytix.dev/mapp/saml/metadata).

The SAML metadata provides necessary information to configure the SAML Identity Provider (IdP).

The IdP must provide a certificate to enable decryption of token. The _crt_ file must be located in the `apps/saml` directory. The file name (without the crt extension) must be provided as environment variable `SAML_IDP_CRT`.

The SSO login url for the IdP must be provided as environment variable `SAML_SSO`.

A SAML login falls back to the `RelayState` value from the POST body or query when the strictly same-site `_redirect` cookie is not delivered with the cross-site IdP POST. This ensures the user lands on their intended page.

The SAML email must match a user record in the ACL to provide user roles. A SAML login will not have administrative rights. A SAML user record does not require a password in the ACL. An administrator can create a user record in the ACL without password through the **/api/user/add endpoint**, e.g. [https://geolytix.dev/mapp/api/user/add?email=dennis.bauszus@geolytix.co.uk](https://geolytix.dev/mapp/api/user/add?email=dennis.bauszus@geolytix.co.uk)

The ACL lookup is performed by the shared `mod/user/redirect.js` module for every SAML login. The v4 `SAML_ACL` environment variable flag no longer exists.

SAML SSO is initiated through the **/saml/login** endpint, e.g. [https://geolytix.dev/mapp/saml/login](https://geolytix.dev/mapp/saml/login)

The mounted routes are `/saml/login`, `/saml/logout`, `/saml/logout/callback`, `/saml/metadata`, and `/saml/acs`. The routes are mounted under the `DIR` base path if one is configured.

# Denial of Service attacks [DoS]
Protecting against Denial of Service (DoS) and Distributed Denial of Service (DDoS) attacks requires reducing your attack surface, scaling your infrastructure, and filtering malicious traffic to ensure your systems remain available and responsive. The XYZ service runs as an Express application which uses the [Express Rate Limit](https://www.npmjs.com/package/express-rate-limit) middleware. It is highly recommended to use additional protection layers provided by Cloudflare or Vercel. XYZ deployed to [Vercel will use sophisticated DDoS proection by default](https://vercel.com/docs/vercel-firewall/ddos-mitigation).

# SQL Injection
SQL injection (SQLi) is a web security vulnerability that allows an attacker to interfere with the queries that an application makes to its database. This can allow an attacker to view data that they are not normally able to retrieve. Queries to a SQL database will never come directly from the MAPP client but must pass through the XYZ service. Queries must be stored as templates with defined parameters. XYZ uses [node-postgres to support parameterized queries](https://node-postgres.com/features/queries), passing your query text unaltered as well as your parameters to the PostgreSQL server where the parameters are safely substituted into the query with battle-tested parameter substitution code within the server itself. The XYZ service itself checks parameters against whitelisted characters. Parameters associated with the MAPP layers must be configured for safe use in the workspace layer configuration. Query templates themselves can be protected by role based access for user requests.

# Cross Site Scripting [XSS]
Cross-site scripting (XSS) is a web security issue that sees cyber criminals execute malicious scripts on legitimate or trusted websites. In an XSS attack, an attacker uses web-pages or web applications to send malicious code and compromise users' interactions with a vulnerable application. Any parameter substitution with user controlled data will be checked to only include white listed character by the parameter validation middleware, and the view module which serves markup to the client.

# Credential Stuffing
Credential stuffing is a cyberattack where criminals use stolen usernames and passwords—typically obtained from previous data breaches—to automatically and systematically gain unauthorized access to user accounts on other online services. Passwords for XYZ users are only stored encrypted in the Access Control List [ACL]. Lost passwords can not be recovered. A beach of the ACL would only provide encrypted passwords.

# Broken Authentication and Session Management
Broken Authentication and Session Management refers to vulnerabilities where login systems and user tokens are improperly implemented, allowing attackers to hijack accounts, steal credentials, or impersonate users. User sessions can be enabled in the XYZ service process configuration. It is recommended to use a short TTL (Time to Live) for user cookies. The user cookie will be refreshed in an active Mapp session. Logging in with valid credentials will terminate any previous session for the same user.

# Insecure Direct Object References [IDOR]
Insecure Direct Object Reference  is an access control vulnerability that occurs when a web app exposes internal identifiers (e.g., database keys or file paths) to users. Attackers exploit this by manipulating the identifier in a request to access or modify unauthorized data belonging to other users.
File paths [eg. for templates] stored in the JSON workspace are never exposed to client requests. Templates are fetched by the XYZ service and compiled into a workspace object with template references for the client. Templates themselves are not accessible to the user. Datasource identifiers are not exposed, nor accepted in user requests. Access control checks are performed for every client request which references a template.

# Cross Site Request Forgery [CSRF / XSRF]
Cross-Site Request Forgery is an attack that tricks a user into executing unwanted, state-changing actions on a web application in which they are currently authenticated. It exploits the browser's implicit trust in the user's active session.
XYZ/MAPP user cookies use the strict SameSite cookie attribute to prevent cookies from being sent in cross-site requests. The attribute is part of the [COOKIE_PROPS](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#cookie_props) default which applies to every cookie set by the XYZ, auth, and SAML apps.
XYZ/MAPP user cookies have a Same-Origin Policy to prevent malicious third-party sites from sending requests with custom headers.
Re-authentication is required for highly sensitive actions like changing a password.

# Supply Chain Attack
All XYZ/Mapp dependencies are actively monitored by the maintainers for vulnerabilities. It is highly recommended to use [pnpm for Supply Chain Security](https://pnpm.io/supply-chain-security).

# Security Misconfiguration
XYZ process environments use moderate defaults for any security configuration [eg. COOKIE_TTL=36000].

# Code Vulnerabilities
Any PR and release must pass a [SonarQube Cloud](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-rules/security-related-rules) scan to identify issues including injection vulnerabilities, insecure configurations, and logic errors.