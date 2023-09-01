# Access
Access to the XYZ Host is controlled through `process.env` variables. By default access is public. Making access implicitly `PUBLIC` by providing an Access Control List (ACL) allows user to register and login to the application with their account. This allows for elevated access privileges defined as user roles.

## Registration

### Verification

### Approval

## Password Reset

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

# Roles

# Authentication Strategy
The Authentication Strategy describes the process of authentication requests to the XYZ API.

## Login

### Cookie

## Logout

# SAML SSO
Single Sign On (SSO) is possible via [SAML 2.0](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language).

Rewrites to the SAML endpoints must be provided.

The [SAML2-JS](https://www.npmjs.com/package/saml2-js) library must be installed.

The SAML Service Provider (SP) requires a unique entity ID defined as environment variable `SAML_ENTITY_ID`.

The SP provider requires a certificate and matching private key. The _pem_ and matching _crt_ files must be located in the repository root. The file name (without the file extension) must be provided as environment variable `SAML_SP_CRT`.

The SAML Assertion Consumer Service (ACS) endpoint is **/saml/acs**, e.g. [https://geolytix.dev/mapp/saml/acs](https://geolytix.dev/mapp/saml/acs). The ACS address must be defined as environment variable `SAML_ACS`.

These above settings enable the SAML metadata endpoint **/saml/metadata`, e.g. [https://geolytix.dev/mapp/saml/metadata](https://geolytix.dev/mapp/saml/metadata).

The SAML metadata provides necessary information to configure the SAML Identity Provider (IdP).

The IdP must provide a certificate to enable decryption of token. The _crt_ file must be located in the repository root. The file name (without the crt extension) must be provided as environment variable `SAML_IDP_CRT`.

The SSO login url for the IdP must be provided as environment variable `SAML_SSO`.

The SAML login can be logged (not recommended in production) with the `auth_token` and `saml_response` logger keys.

The SAML email must match a user record in the ACL to provide user roles. A SAML login will not have administrative rights. A SAML user record does not require a password in the ACL. An administrator can create a user record in the ACL without password through the **/api/user/add endpoint**, e.g. [https://geolytix.dev/mapp/api/user/add?email=dennis.bauszus@geolytix.co.uk](https://geolytix.dev/mapp/api/user/add?email=dennis.bauszus@geolytix.co.uk)

ACL lookup for SAML SSO is enabled with the `SAML_ACL` environment variable flag.

SAML SSO is initiated through the **/saml/login** endpint, e.g. [https://geolytix.dev/mapp/saml/login](https://geolytix.dev/mapp/saml/login)
