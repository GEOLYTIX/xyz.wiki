A XYZ instance may authenticate users against an identity provider other than the built-in login or [SAML](https://github.com/GEOLYTIX/xyz/wiki/Security#saml-sso). The `apps/auth` application in the [monorepo](https://github.com/GEOLYTIX/xyz/wiki/Monorepo) is a working template for such a provider.

The v4 request auth redirect contained a SAML specific branch, and SAML and the built-in login each signed their own cookies and performed their own ACL lookups. As of v5 the ACL lookup, the JWT cookie signing, and the redirect are handled by a single shared module for every provider.

## AUTH_PATH

The optional [AUTH_PATH](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#auth_path) environment variable is the single value which drives the login and logout routes.

```json
"AUTH_PATH": "/custom"
```

* The `validateRequestAuth` middleware redirects an unauthenticated request on a PRIVATE instance to `${DIR}${AUTH_PATH}/login` instead of the default `${DIR}/api/user/login`.
* The value is provided to view templates as `{{authPath}}` param from which the MAPP login and logout links are rendered.

The value is normalised with a leading and without a trailing slash.

## The auth app

The `apps/auth/server.js` script imports the XYZ router and mounts three additional routes onto it.

| Route | Module |
| --- | --- |
| `${DIR}/custom/login` | Serves the login form. |
| `${DIR}/custom/verify` | Verifies the credentials [POST] and signs the user cookie. |
| `${DIR}/custom/logout` | Destroys the user cookie and redirects to the base directory. |

```js
const router = createRouter([
  rootRedirect,
  validateRequestParams,
  validateRequestAuth,
]);

router.get(`${xyzEnv.DIR}/custom/login`, custom_login);
router.get(`${xyzEnv.DIR}/custom/logout`, custom_logout);
router.post(
  `${xyzEnv.DIR}/custom/verify`,
  [express.urlencoded({ extended: true }), express.json({ limit: '5mb' })],
  custom_verify,
);
```

The app is started from the repository root with the dev script.

```console
pnpm dev:auth
```

## The redirect module

A provider must hand a user object to the `mod/user/redirect.js` module of the XYZ app. The module performs the ACL lookup for the `lookup` flag, signs the JWT cookie, resolves the redirect target from the user object or the `_redirect` cookie, destroys the redirect cookie, and sends the 302 response.

```js
import redirect from '@geolytix/xyz-app/mod/user/redirect.js';

export function custom_verify(req, res) {
  const user = {
    email: req.body.username,
    lookup: true,
  };

  return redirect(req, res, user);
}
```

The email of the authenticated user must match a record in the [ACL](https://github.com/GEOLYTIX/xyz/wiki/Security#acl) to provide the user roles. The ACL record does not require a password, which restricts the account to the alternative authentication method.

The `mod/utils/redirect.js` module and its `setRedirect` export of previous releases have been removed.

## Cookies

Cookie attributes come from [COOKIE_PROPS](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#cookie_props) and must be interpolated into any cookie a provider sets itself. A revocation must use the same attributes for the browser to accept the removal.

```js
res.setHeader(
  'Set-Cookie',
  `${xyzEnv.TITLE}=null; Max-Age=0; ${xyzEnv.COOKIE_PROPS}`,
);
```

## Provider request signature

The verification of a signed provider request was provided as `keyVerification()` in v4. It is now the `apps/auth/providerRequestSignature.js` module which **is not wired into the default server**. A deployment which relies on signed provider URLs must mount the module in its own middleware chain.

The module verifies the signature with the private key held in `xyzEnv.WALLET` for the `key_id` request param. The wallet holds the `*.pem` files matching the [SIGN_*](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#sign_) variables, read from the [XYZ_CWD](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment#xyz_cwd).

## Deployment

The auth app carries its own `vercel.json` with paths relative to the repository root and must be deployed to its own Vercel project.

```console
vercel --prod --local-config=apps/auth/vercel.json
```
