# Login in your application

Your application is an OpenID Connect client of the Verifier. It uses the Authorization Code Flow with PKCE, as with any OIDC provider. The login screen is what changes: the Verifier asks the user to present their credential with the wallet. If the wallet is on another device, the user scans a QR code. If it is on the same device, the user taps a button.

[:material-file-document: **Verifier API reference**](../api-reference/verifier.en.md){ .md-button .md-button--primary }
[:material-account-multiple: SSO across applications](../guides/sso-multi-app.en.md){ .md-button }

??? tip "When to use this guide?"
    - Your application can integrate an OIDC provider (Spring Security, Auth.js, oidc-client-ts, a library certified by the OpenID Foundation…).
    - Your application does not use its own IdP. If it does, follow [Your IdP as a broker](idp-broker.en.md).

??? info "Prerequisites"
    - Your application, **registered as a client** of the tenant. See [the registration](index.en.md#client-registration).
    - An **OIDC library** with Authorization Code, PKCE `S256` and `ES256` signatures.
    - With a server: an **EC P-256 key pair** and a public URL with your public key in JWKS format.

!!! abstract "In summary"
    1. **[Start the authorization](#step-1-start-the-authorization)** with PKCE `S256`, a new `state` and a `nonce`.
    2. **[Redeem the code](#step-2-redeem-the-code)** and validate the ID Token with the keys from the discovery.
    3. **[Read the attributes](#step-3-read-the-attributes)** and link the login to your user.
    4. **[Keep and close the session](#step-4-keep-and-close-the-session)**.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant App as Your application
    participant Browser as Browser
    participant Verifier as EUDIStack Verifier
    participant Wallet as Wallet

    App->>Browser: Redirects to /verifier/oidc/authorize (PKCE, state, nonce)
    Browser->>Verifier: Authorization request
    Verifier-->>Browser: Login screen (QR or button)
    Wallet->>Verifier: Presents the credential
    Verifier->>Verifier: Signature, trusted issuer, expiry and revocation
    Verifier-->>Browser: Returns to your redirect_uri?code=…&state=…&iss=…
    App->>Verifier: POST /verifier/oidc/token (code + code_verifier)
    Verifier-->>App: id_token, access_token and refresh_token
```

The Verifier checks the credential before it issues the code. If the credential is revoked or expired, or its issuer is not trusted, the login does not finish and your application receives no code.

---

## Client types

| Type | For whom | Authentication in the redemption | PKCE |
|---|---|---|---|
| **Confidential** | Applications with their own server | `private_key_jwt`: a JWT signed in `ES256` with your private key (RFC 7523) | Mandatory, `S256` |
| **Public** | Applications with no server: SPA or mobile application | None (`none`) | Mandatory, `S256` |

If you have a server, choose the confidential client. The tokens stay on your server, and the redemption needs your private key in addition to the PKCE verifier.

---

## Step 1: Start the authorization

Redirect the browser to the `authorization_endpoint` from the discovery:

```http
GET /verifier/oidc/authorize?
  response_type=code&
  client_id=<your-client-id>&
  redirect_uri=https%3A%2F%2Fportal.empresa.example%2Foidc%2Fcallback&
  scope=openid%20learcredential%20offline_access&
  state=4f1c2a9e-7b3d-4c8e-9a51-2d6f0e8b7c13&
  nonce=b8e2d1f4-3a6c-4e9b-8d70-1c5a9f2e6b48&
  code_challenge=i2oTsSGNMAWUkSB6JyeIQCXdDX5gPVEN_N3XmccjYNo&
  code_challenge_method=S256
```

| Parameter | Value |
|---|---|
| `response_type` | Always `code`. |
| `client_id` | The one from your registration. |
| `redirect_uri` | One from your registration, exactly the same: scheme, host, port and path. |
| `scope` | `openid learcredential offline_access`. `learcredential` requests the LEARCredentialEmployee. `offline_access` requests the Refresh Token. Request only the scopes of your registration. |
| `state` | A random value, **new on each login**, of up to 2048 characters. Keep it in the browser session and check it on return. The Verifier rejects a `state` that is already in use. |
| `nonce` | A new random value on each login. It comes back in the ID Token: check it. |
| `code_challenge`, `code_challenge_method` | PKCE: `BASE64URL(SHA-256(code_verifier))` and always `S256`. Mandatory for all clients. The Verifier rejects `plain`. |

---

## Step 2: Redeem the code

The browser returns to your `redirect_uri` with `code`, `state` and `iss`. Before you redeem the code:

1. Check that `state` is the one you kept for this browser.
2. Check that `iss` is equal to the `issuer` from the discovery (RFC 9207).

Redeem the code at the `token_endpoint` as soon as possible: it is single-use.

=== "Confidential client"

    ```http
    POST /verifier/oidc/token
    Content-Type: application/x-www-form-urlencoded

    grant_type=authorization_code&
    client_id=<your-client-id>&
    code=e7e168e7-6a02-42d8-ad9f-0b5edb51ba6f&
    redirect_uri=https%3A%2F%2Fportal.empresa.example%2Foidc%2Fcallback&
    code_verifier=nCk4LYmjcikQMRfI7rNzci1wnC8sn6kuVfDxj5qvF6k&
    client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer&
    client_assertion=eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6InBvcnRhbC0yMDI2In0…
    ```

    The `client_assertion` is a JWT signed with your private key in `ES256`. Its header has the `kid` from your JWKS:

    ```json
    {
      "iss": "<your-client-id>",
      "sub": "<your-client-id>",
      "aud": "https://<tenant>.eudistack.net/verifier",
      "jti": "0b9d3c2e-5f61-4a8b-9e47-1d2c3b4a5f60",
      "iat": 1794304160,
      "exp": 1794304280
    }
    ```

    `aud` is the `issuer` from the discovery. The Verifier also accepts the `token_endpoint`. Use a new `jti` and a short expiry on each redemption.

=== "Public client"

    ```http
    POST /verifier/oidc/token
    Content-Type: application/x-www-form-urlencoded

    grant_type=authorization_code&
    client_id=<your-client-id>&
    code=e7e168e7-6a02-42d8-ad9f-0b5edb51ba6f&
    redirect_uri=https%3A%2F%2Fportal.empresa.example%2Foidc%2Fcallback&
    code_verifier=nCk4LYmjcikQMRfI7rNzci1wnC8sn6kuVfDxj5qvF6k
    ```

The response contains the three tokens:

```json
{
  "access_token": "eyJraWQiOiJkaWQ6a2V5Ono…",
  "id_token": "eyJraWQiOiJkaWQ6a2V5Ono…",
  "refresh_token": "FvqdvpiHzeroCq4f6VVdFJ1CvfMxDdWqpMx-3k0e4PI",
  "token_type": "Bearer",
  "expires_in": 899
}
```

**Validate the ID Token** before you use it (OpenID Connect Core §3.1.3.7):

- The signature, with the key from the `jwks_uri` whose `kid` matches the one in the header. The Verifier signs in **`ES256`** (EC P-256). If the `kid` is not in your stored keys, download the `jwks_uri` one more time, at most once per minute. If it is still missing, reject the token.
- `iss` equal to the `issuer` from the discovery, `aud` equal to your `client_id`, `exp` in the future, `iat` not in the future (with a margin of a few seconds) and `nonce` equal to the one you sent.

!!! warning "Configure `ES256` in your library"
    The discovery announces `RS256` in `id_token_signing_alg_values_supported`, but the Verifier signs in `ES256`. Some libraries take the algorithm from the discovery or use `RS256` by default, for example Spring Security. Configure `ES256` explicitly.

---

## Step 3: Read the attributes

With the LEARCredentialEmployee, the ID Token contains these attributes:

| Claim | Meaning |
|---|---|
| `sub` | The person's email in their credential (`mandatee.email`). |
| `email` | The same email. |
| `email_verified` | Always `true`: the email comes from a credential signed by their organization. |
| `given_name`, `family_name`, `name` | First name, last names and full name. |
| `mandatee` | The person's data: `firstName`, `lastName`, `email` and `id`. |
| `mandator` | Their organization: `organizationIdentifier` (for example `VATES-B12345678`), `organization`, `country`… |
| `power` | Their powers: a list of `type`, `domain`, `function` and `action`. |
| `auth_time` | Time of the presentation. |

```json
{
  "iss": "https://<tenant>.eudistack.net/verifier",
  "sub": "maria.garcia@empresa.example",
  "aud": "<your-client-id>",
  "iat": 1794303714,
  "exp": 1794303774,
  "auth_time": 1794303714,
  "nonce": "b8e2d1f4-3a6c-4e9b-8d70-1c5a9f2e6b48",
  "email": "maria.garcia@empresa.example",
  "email_verified": true,
  "given_name": "María",
  "family_name": "García López",
  "name": "María García López",
  "mandatee": { "firstName": "María", "lastName": "García López", "email": "maria.garcia@empresa.example", "id": "did:key:zDnae…" },
  "mandator": { "organizationIdentifier": "VATES-B12345678", "organization": "EMPRESA EJEMPLO SL", "country": "ES" },
  "power": [{ "type": "domain", "domain": "<tenant>", "function": "Onboarding", "action": ["Execute"] }]
}
```

The data in the example is synthetic. Read only the claims in this table: do not depend on other claims of the token.

### Link the login to your user

The ID Token tells who the person is. Your application decides if the person is one of its users and what they can do:

1. **Find the account by email** (`email`), case-insensitive. Do not create a new account if none exists: reject the login.
2. **Check the organization.** `mandator.organizationIdentifier` must be an organization that you accept.
3. **Pin the identity on the first login.** Store `iss` and `sub` in the account. On the next logins, require the same values.
4. **Apply your access rule.** For example, the account must be active, or `power` must contain the power that your application requires.

The details and the risks are in [Account linking](idp-broker.en.md#account-linking). They apply to your application the same as to an IdP.

### The Access Token

The Access Token is a JWT signed with the same keys. Use it to call your own APIs. To validate it, check the `ES256` signature, `iss`, `aud`, `exp` and `iat`, and check that `scope` contains `learcredential`.

An API cannot check `nonce`. The two tokens have the same signature and the same `aud`, and the ID Token has no `scope`: without this check, your API would also accept an ID Token.

---

## Step 4: Keep and close the session

### Token lifetimes

| Token | Lifetime | What to do when it expires |
|---|---|---|
| Authorization code | Single use | Redeem it as soon as you receive it. |
| ID Token | 60 seconds | Validate it when you receive it and open your own session. |
| Access Token | 15 minutes | Request a new one with the Refresh Token. |
| Refresh Token | 12 hours, single use. Each renewal gives a new one. | Start a new login. |

### Store the tokens

- **With a server.** Store the tokens only on the server. Send the browser only your session cookie, with `HttpOnly`, `Secure` and `SameSite`.
- **Without a server.** Keep the tokens in memory. Do not use `localStorage` or `sessionStorage`. On mobile, use the secure storage of the system (Keychain or Keystore).
- **Never** send the Refresh Token to your APIs or write it to logs.

### Renew with the Refresh Token

```http
POST /verifier/oidc/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
client_id=<your-client-id>&
refresh_token=FvqdvpiHzeroCq4f6VVdFJ1CvfMxDdWqpMx-3k0e4PI&
client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer&
client_assertion=eyJhbGciOiJFUzI1NiIs…
```

A public client omits `client_assertion_type` and `client_assertion`. Each redemption returns a new Refresh Token: always keep the latest one.

The ID Token of a renewal does not contain `given_name`, `family_name` or `name`. Read these attributes from the ID Token of the login and keep them in your session.

!!! warning "You set the maximum session duration"
    - Each new Refresh Token lasts 12 more hours. Set a maximum duration in your application, and then request a new login.
    - The renewal does not check the credential again. Before a sensitive operation, request a new login if the last one is old.
    - A platform restart invalidates the Refresh Tokens. On any response that is not `200`, start a new login.

### Close the session

Redirect the browser to the `end_session_endpoint` from the discovery:

```http
GET /verifier/oidc/logout?
  id_token_hint=<latest id_token>&
  post_logout_redirect_uri=https%3A%2F%2Fportal.empresa.example%2F&
  state=9c1e…
```

The Verifier returns to your `post_logout_redirect_uri` with the `state`. Delete the session and the tokens of your application, also if the Verifier does not return. Do not write this full URL to your logs: it contains the `id_token_hint`.

---

## Errors

| Situation | What happens | What to do |
|---|---|---|
| `redirect_uri` that is not in your registration | The Verifier shows its error page and does not return to your application. | Use the exact address from the registration. |
| `client_id` that does not exist in the tenant | `403` with no redirect. | Check the `client_id`, and check that the discovery is the one for the environment of your registration. |
| Repeated `state` | Verifier error page with `state already in use`. | Generate a new `state` on each login. |
| `scope` without `learcredential` | Your `redirect_uri` receives `error=invalid_scope` with your `state`. | Request `openid learcredential`. |
| No PKCE, or with `plain` | The redemption responds `400 {"error":"invalid_grant"}`. | Send `code_challenge` with `S256` and its `code_verifier`. |
| Code already redeemed, or `code_verifier` that does not match | `400 {"error":"invalid_grant"}` | Start a new login. |
| `client_assertion` with a bad signature, expired or with another `aud` | `401 {"error":"invalid_client"}` | Sign in `ES256` with the key from your JWKS, with `aud` equal to the `issuer`. |
| The user does not present their credential in time | Your `redirect_uri` receives `error=access_denied&error_description=login_timeout` with your `state`. | Offer to try again. |
| The ID Token signature does not validate | Your library rejects the token. | Configure `ES256` and take the keys from the `jwks_uri`. |

??? warning "Security considerations"
    - Generate a new `state` and a new `nonce` on each login, and check them when the user returns.
    - Always validate the signature and the claims of the ID Token before you open your session.
    - Store the private key of your client in a secrets manager. Publish only the public key in your JWKS.
    - Do not write the tokens, the `client_assertion` or the logout URL to your logs.
    - Do not create accounts from the ID Token: reject the login when the email belongs to no account.

---

## From the testing environment to production

1. **Testing.** Check the login, the redemption, the validation, the link to your user, the renewal and the logout.
2. **Production registration.** [Ask support](../../support.en.md) for the registration with your production addresses.
3. **Go-live.** Change the discovery and the `client_id` in your configuration.

---

## Next steps

- Share the session between your applications: [SSO across applications](../guides/sso-multi-app.en.md).
- See the endpoints, the grants and the tokens in the [Verifier API reference](../api-reference/verifier.en.md).
