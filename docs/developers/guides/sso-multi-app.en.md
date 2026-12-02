# SSO across applications

With SSO, the user presents their credential once. Then the other applications of the same tenant let them in without scanning the QR code again. It works for your own applications and for third-party ones. For example, your own management portal and a supplier's portal.

The Verifier keeps a **tenant authentication session** and shares it with the applications the tenant has authorised. SSO does not change the OIDC contract you already integrated: the login is the same, and the Verifier decides whether the QR code is necessary.

[:material-file-document: **Verifier API reference**](../api-reference/verifier.en.md){ .md-button .md-button--primary }
[:material-login: Login in your application](../verifier/login-app.en.md){ .md-button }

??? tip "When to use this guide?"
    Use this guide if:

    - Your application **already signs users in with the Verifier** as an OIDC IdP (credential login). If it does not yet, start with [Integrate with the Verifier](../verifier/index.en.md).
    - You want your users to **get in without the QR code** when they already signed in to another application of the same tenant.
    - You need to decide **who can use your application** based on the powers in their credential.

    If your integration is a backend service with no user present, see [M2M authentication](../verifier/m2m.en.md) instead.

??? info "Prerequisites"
    - Your application, registered as an **OIDC client** of the tenant and working with the credential login.
    - **SSO enabled** for the tenant and your `client_id` in its **eligible applications catalog**. The EUDIStack team does this at your request: see [Before you start](#before-you-start-turn-on-sso).
    - An **OIDC library** that supports authorization code with PKCE and lets you add `prompt` and `max_age` to the request.

!!! abstract "In short"
    1. **[Request activation](#before-you-start-turn-on-sso)** from the EUDIStack team with your application's details.
    2. **[Start the standard OIDC login](#step-1-start-the-login)**, without `prompt`. If there is an SSO session, you receive the `code` without the QR code.
    3. **[Decide access with the powers in the token](#step-2-authorise-with-the-powers-in-the-token)**. The Verifier authenticates, but it does not decide who gets into your application.
    4. **[Close the session through the Verifier](#step-3-close-the-session)** and listen for logout notifications from the other applications.

!!! info "Since Verifier version 3.4.0"
    Up to version 3.3, the Verifier only reused the session when the request carried `prompt=none`. Thus every application had to ask for a silent login first. Since 3.4.0 the standard login is sufficient. If your application already makes the `prompt=none` attempt, it continues to work as before.

---

## How it works

The Verifier creates the SSO session on the first credential login, whichever application it happens in. It keeps the session in a cookie scoped to the tenant's root domain. The browser presents this cookie to the Verifier on every login, whichever application it comes from.

```mermaid
sequenceDiagram
    autonumber
    participant App1 as Application A
    participant App2 as Application B
    participant Browser as User's browser
    participant Verifier as EUDIStack Verifier
    participant Wallet as EUDI Wallet

    Note over App1,Wallet: 1. First login (identical to the standard flow)
    App1->>Browser: redirects to /verifier/oidc/authorize
    Browser->>Verifier: Authorization Request
    Verifier-->>Browser: login page + QR code (+ login binding cookie)
    Browser->>Wallet: the user scans the QR code and presents their credential
    Wallet->>Verifier: valid presentation response
    Verifier-->>Browser: notice to the login page: login completed
    Browser->>Verifier: login completion (with the binding cookie)
    Verifier-->>Browser: redirect to App A + code + Set-Cookie __Secure-sso-<tenant>
    App1->>Verifier: code exchange
    Verifier-->>App1: id_token (with sid and power) + access_token

    Note over App2,Verifier: 2. Second application, same user, same browser session
    App2->>Browser: redirects to /verifier/oidc/authorize (standard login, no prompt)
    Browser->>Verifier: GET /authorize (Cookie __Secure-sso-<tenant>)
    Verifier->>Verifier: valid session + App B in the SSO catalog
    Verifier-->>Browser: redirect to App B + code (no UI, no QR code)
    App2->>Verifier: code exchange
    Verifier-->>App2: id_token (with sid and power) + access_token
```

What each party does:

| Party | Does | Does not |
|---|---|---|
| **Verifier** | Authenticates the user with their credential and keeps the SSO session. In the token, it gives who the user is and which powers they hold. | Decide whether the user may use your application. Close your application's local session. |
| **Your application** | Starts the login and decides access from the powers in the token. Manages its own session and tells the Verifier about logouts. | Read or modify the SSO cookie. |
| **EUDIStack team** | Enables SSO for the tenant and adds your application to the catalog. | Define the powers your application requires. |

The user can present the credential from their phone. In that case, the Verifier still issues the cookie in the browser that started the login. Your application does not need to do anything special: it receives the `code` at its `redirect_uri` as usual.

---

## Before you start: turn on SSO

SSO is not self-service. The EUDIStack team enables it for each tenant and each application.

**1. Gather your application's details.** [Contact support](../../support.en.md) and send this information:

| Item | Example | What it is for |
|---|---|---|
| Tenant | `myorganisation` | The SSO session is per tenant. |
| Root domain | `myorganisation.eudistack.net` | The session cookie's domain. The host of the tenant's Verifier must sit under it. If the tenant already has SSO, it is already configured. |
| `client_id` of each application | `management-portal` | To add it to the eligible applications catalog. |
| `redirect_uri` | `https://management.myorganisation.eudistack.net/callback` | Already registered for the credential login. Review it if it changed. |
| `post_logout_redirect_uri` | `https://management.myorganisation.eudistack.net/` | Where the user returns after [logout](#step-3-close-the-session). |
| `backchannel_logout_uri` (recommended) | `https://management.myorganisation.eudistack.net/backchannel-logout` | To receive logouts made in other applications. HTTPS required. |
| Session duration (optional) | 4 h lifetime, 15 min idle | Only if the [defaults](#session-duration) do not suit you. |
| Powers your application requires | `domain · MYORGANISATION · Support · Read` | We do not configure them. But they help to check that your users hold credentials with those powers. See [Step 2](#step-2-authorise-with-the-powers-in-the-token). |

**2. Wait for confirmation.** The team turns on `ssoEnabled` for the tenant and configures the root domain. It also adds your `client_id` to the catalog.

**3. Check that it works.** Sign in to another application in the catalog and open yours in the same browser. You get in without seeing the QR code.

!!! warning "Adding an application means trusting it with the user's session"
    While the SSO session is valid, any `client_id` in the catalog obtains an `id_token` for the user. The user does not present their credential again or see any screen. This applies equally to third-party applications. Only add those you trust as much as your own. When an application no longer needs access, ask the team to remove it from the catalog. The EUDIStack team manages the catalog.

---

## Step 1: Start the login

Send the standard authorization request (authorization code + PKCE), without `prompt`. The Verifier decides whether the QR code is necessary:

```mermaid
flowchart TD
    A["Your application needs<br>to authenticate the user"] --> B["/authorize<br>(standard login, no prompt)"]
    B --> C{"Valid SSO session<br>and your application<br>in the catalog?"}
    C -->|yes| D["code at your redirect_uri<br>(in without QR code)"]
    C -->|no| E["Login page with QR code"]
    E --> D
```

```http
GET /verifier/oidc/authorize?
  response_type=code&
  client_id=management-portal&
  scope=openid learcredential&
  state=Xq7mZ2pL9vT4rN8sK3wY&
  redirect_uri=https://management.myorganisation.eudistack.net/callback&
  code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&
  code_challenge_method=S256
```

Exchange the `code` at the token endpoint as in the credential login. You receive an `id_token` and an `access_token`. Keep the `sid` from the `id_token`: you will need it for [logout](#step-3-close-the-session).

!!! warning "Generate a new random `state` for every request"
    The Verifier identifies each login in progress by its `state`. A QR-code login can stay in progress for up to 10 minutes. If your application starts a QR-code login with a `state` that is still in progress, the Verifier rejects it. It responds with `invalid_request: state already in use` and shows its error page. In a tenant with SSO, the Verifier allows one exception: a retry from the same browser, with the same `client_id` and the same `redirect_uri`. Common OIDC libraries already generate a different `state` for each request. Do not use fixed or predictable values.

### Behaviour by `prompt`

| `prompt` | Reusable SSO session | No reusable session |
|---|---|---|
| Absent | `code` without QR code | QR-code login, as usual |
| `none` | `code` without QR code | `error=login_required` or `error=interaction_required`, with no screen shown ([see below](#optional-check-the-session-with-promptnone)) |
| `login` | QR-code login: the user presents their credential again. The Verifier replaces the SSO session with a new one, with a different `sid` | QR-code login |
| `none` with another value (e.g. `none login`) | `error=invalid_request` | `error=invalid_request` |

The session is **reusable** when it meets all these conditions:

- The browser presents a valid SSO session of the tenant.
- Your `client_id` is in the catalog.
- If you send `max_age`, the session is more recent than that limit.

The Verifier treats as absent the `prompt` values that it does not support (`consent`, `select_account`).

A request can carry a request object (`request` or `request_uri`). In that case, the Verifier reads `prompt` and `max_age` **only** from the signed JWT's claims (RFC 9101 §6.3). It ignores those in the query.

### Forcing a fresh authentication

Before a sensitive operation you can require the user to present their credential even if there is an SSO session:

- **Always:** add `prompt=login`. The Verifier always shows the QR code.
- **If the login is old:** add `max_age=<seconds>`. The Verifier shows the QR code if the credential login is older than that number of seconds. The value must be a non-negative integer. A malformed value (negative, decimal or non-numeric) receives `error=invalid_request`. The Verifier ignores a value above 86400 (24 hours).

In both cases, the `id_token` carries the `auth_time` of the credential login. Thus you can also check its age yourself. After the new login, the Verifier replaces the previous SSO session with a new one with a different `sid`. See the [current logout limitation](#3b-the-user-logs-out-in-another-application).

### Optional: check the session with `prompt=none`

With `prompt=none` the Verifier never shows screens or a QR code: it resolves the request immediately or returns an error immediately. You only need it if you want to know, when your application starts, whether the user has a session. And if they do not have one, you do not want to **send them to the login page**. For example, to show a public home page with a "Sign in" button. If your application goes to the login immediately on start, you do not need it.

Add `prompt=none` to the request above and handle the response:

| Result | Meaning | What your application does |
|---|---|---|
| `?code=...` | There is a valid SSO session and your application is in the catalog. | Exchange the `code` as in the normal flow. |
| `?error=login_required` | There is no usable SSO session: it was never established, it expired or it belongs to another tenant. Also if it is older than the `max_age` you sent, or if the tenant has no SSO. | Treat the user as not authenticated. When they need to sign in, start the login without `prompt`. |
| `?error=interaction_required` | There is a valid SSO session, but your `client_id` is not in the catalog. | Same as `login_required`, and review the [requirements](#before-you-start-turn-on-sso). |

!!! warning "A single attempt, with a full-page redirect"
    Make the `prompt=none` attempt **only once** per application load. Store a flag, for example in `sessionStorage`. This prevents a redirect loop if the Verifier responds with an error. Make the attempt with a normal browser redirect. The Verifier does not allow its pages inside an iframe. If your OIDC library performs the silent login in a hidden iframe (*silent renew*), turn it off.

---

## Step 2: Authorise with the powers in the token

The Verifier **authenticates** the user. On the QR-code login it checks three things: that their credential is valid, that a trusted issuer issued it and that it is not revoked. It **does not decide** whether the user may use your application. Anyone with a valid credential of the tenant can complete the login. With SSO, they will also do so without the QR code. Each application decides who gets in and what they can do, based on the powers in the token.

!!! warning "Reusing the session does not re-check the credential"
    When the user gets in through SSO, the Verifier gives the credential data. This is the data as it checked it on the QR-code login. It does not check again whether the credential has been revoked or has expired since. If an operation needs that recent check, force a new login with `prompt=login` or `max_age`.

### Where the powers are

The powers are in the `power` claim, in both the `id_token` and the `access_token`. It is the list of powers of the credential's mandate, as the issuer signed it:

```json
{
  "iss": "https://myorganisation.eudistack.net/verifier",
  "sub": "john.smith@company.com",
  "aud": "management-portal",
  "sid": "lB5MkWLQFqqjC46kaVZaPc2Hj8hfmJSdmDusGH6FV2k",
  "mandator": {
    "organization": "Company Ltd.",
    "organizationIdentifier": "VATES-12345678",
    "country": "ES"
  },
  "power": [
    { "type": "domain", "domain": "MYORGANISATION", "function": "Onboarding", "action": ["Execute"] },
    { "type": "domain", "domain": "MYORGANISATION", "function": "Support", "action": ["Read", "Create"] }
  ]
}
```

`mandator` is the organisation that grants the powers. `mandatee` (not in the example) is the person that receives them.

### How to read a power

A power says what its holder can do and where. It has four parts:

| Field | Meaning | Example |
|---|---|---|
| `type` | What the power is exercised over. `organization`: governing the tenant or organisation itself. `domain`: acting within it on behalf of the user's organisation. | `domain` |
| `domain` | Which tenant or organisation it applies to. | `MYORGANISATION` |
| `function` | Which area it acts on. Each application defines its own. | `Support` |
| `action` | Which operations it allows in that area. It can be a string or a list. | `["Read", "Create"]` |

The example above reads: *John can read and create in the Support area of the MYORGANISATION tenant, on behalf of Company Ltd.*

### What your application checks

1. **Validate the token before reading it.** Check the signature with the keys from the Verifier's `jwks_uri`. Also check `iss`, `aud` (your `client_id`) and `exp`. A power that does not come in a signed token has no value.
2. **Look for a matching power.** Go through `power` and look for a power that meets these conditions:

    - Its `domain` is your tenant or organisation. Compare it **case-insensitively**: `MYORGANISATION` and `myorganisation` are the same.
    - Its `function` and `action` are those the operation requires.

    Treat `action` as a list even when it arrives as a string.

3. **If there is none, deny.** The user is authenticated but not authorised. Show them an access denied message. Do not send them back to the login: they would get in again without the QR code and the result would be the same.
4. **Do the check in the backend.** Before each operation, check the powers of the `access_token` in your API. In a single-page application, use the `id_token` to show or hide options.

The same check in Java:

```java
boolean hasPower(List<Map<String, Object>> powers, String tenant, String function, String action) {
    return powers.stream().anyMatch(p ->
        tenant.equalsIgnoreCase((String) p.get("domain"))
            && function.equals(p.get("function"))
            && asList(p.get("action")).contains(action));
}

List<?> asList(Object value) {
    return value instanceof List<?> list ? list : List.of(value);
}
```

And in TypeScript:

```typescript
function hasPower(powers: Power[], tenant: string, fn: string, action: string): boolean {
  return powers.some(p =>
    p.domain?.toLowerCase() === tenant.toLowerCase()
      && p.function === fn
      && [p.action].flat().includes(action));
}
```

!!! tip "Define your application's powers and publish them"
    You decide the `function` and `action` values each operation requires. Publish them. Then the tenant administrator knows which powers to put in the credentials of your users. For example: "to open tickets, `domain · <tenant> · Support · Create`".

??? note "Credentials with `tmf_` fields"
    Some older credentials carry the power fields with the `tmf_` prefix (`tmf_type`, `tmf_domain`, `tmf_function`, `tmf_action`). The Verifier gives them as they are in the credential. If your users can hold such credentials, read those names too.

---

## Step 3: Close the session

There are two sessions, each controlled by a different party:

| | Your application's session | The tenant's SSO session |
|---|---|---|
| **Controlled by** | Your application | The Verifier |
| **Purpose** | Knowing whether the user is signed in to your application | Knowing whether the user can get into other applications without scanning the QR code |
| **Ends** | When your application closes it or it expires, per your configuration | On logout in any application, or on expiry (see [Session duration](#session-duration)) |

The Verifier cannot close your application's session. Thus logout has two parts:

| Situation | What your application does | Required? |
|---|---|---|
| The user logs out **in your application** | Redirect them to the Verifier's logout endpoint ([3a](#3a-the-user-logs-out-in-your-application)) | Yes |
| The user logs out **in another application** | Receive the Verifier's notification and close its local session ([3b](#3b-the-user-logs-out-in-another-application)) | Recommended |

### 3a. The user logs out in your application

1. Delete your local session.
2. Redirect the user to the Verifier's logout endpoint (OIDC RP-Initiated Logout 1.0):

    ```http
    GET /verifier/oidc/logout?
      id_token_hint=<the id_token you received>&
      post_logout_redirect_uri=https://management.myorganisation.eudistack.net/
    ```

3. The Verifier closes the SSO session immediately. It notifies the other applications that used the session (see [3b](#3b-the-user-logs-out-in-another-application)). It returns the user to your `post_logout_redirect_uri`, which must be registered for your `client_id`.

!!! warning "Deleting only your local session does not end SSO"
    If your application skips step 2, the SSO session stays valid. The next login lets the user in again without asking for the credential.

### 3b. The user logs out in another application

The Verifier notifies your application with OIDC Back-Channel Logout 1.0: a server-to-server call to your `backchannel_logout_uri`, without going through the user's browser.

```mermaid
sequenceDiagram
    autonumber
    participant AppA as Application A
    participant Verifier as EUDIStack Verifier
    participant AppB as Your application

    AppA->>Verifier: GET /oidc/logout (the user logs out in A)
    Verifier->>Verifier: closes the SSO session
    Verifier->>AppB: POST backchannel_logout_uri (logout_token)
    AppB->>AppB: closes the local session for that sid
    AppB-->>Verifier: 200 OK
```

Your endpoint receives a `POST` with the `logout_token` in the body (see [logout_token contents](#logout_token-contents)). Your endpoint must:

1. **Validate the token.** Check these items:

    - The signature, with the keys from the Verifier's `jwks_uri`.
    - The header `typ=logout+jwt`.
    - `iss` and `aud` (your `client_id`).
    - `exp`. The token expires after 2 minutes.
    - That `events` contains `http://schemas.openid.net/event/backchannel-logout`.

2. **Close the local session** associated with the `sid`. It is the same `sid` you received in the `id_token`.
3. **Respond `200 OK` within 5 seconds.** The Verifier treats any other response as a failure and retries the delivery.

The application that started the logout does not receive this notification.

!!! warning "Current limitation: not every application is notified"
    The Verifier notifies the applications that got in **by reusing the session**, with or without `prompt=none`. Today there are three cases in which an application does not receive the `logout_token`:

    - **The application of the QR-code login** is not registered as a recipient. It is the application that created the SSO session. It is registered if it later gets in again by reusing the session.
    - **An application that gets in through SSO less than 1 minute after** the login or the last reuse is not registered either.
    - **After a new QR-code login**, the Verifier replaces the previous session with another one with a different `sid`. This new login occurs with `prompt=login`, with `max_age` or in an application outside the catalog. Applications that hold the previous `sid` are not notified.

    Until this limitation is fixed, these applications only learn about the logout when their local session expires. Use a short local session if your application handles sensitive data.

??? warning "If your application does not listen for the notification, the user stays signed in"
    The `backchannel_logout_uri` is optional. But without it, your application does not learn about logouts made in others. If the user logs out in another application of the tenant:

    - **They stay signed in to your application** until your local session expires or they log out of it too.
    - When your local session expires, the next login shows them the QR code (with `prompt=none`, you receive `login_required`). Thus the logout eventually reaches your application, but late.
    - **The Verifier does not revoke tokens already issued.** Your `access_token` stays valid until it expires. Thus you cannot use it to detect the logout either.

    This is a risk if someone else uses the same computer later. The user believes they have logged out, but that person still has access to your application. If your application handles sensitive data, publish the `backchannel_logout_uri`.

---

## Errors

Every response from the Verifier at your `redirect_uri`, success or error, keeps any query the registered `redirect_uri` already has. It also adds `state` (the one from your request) and `iss`. On error, it also adds `error` and `error_description`:

| `error` | Cause | What to do |
|---|---|---|
| `login_required` | With `prompt=none`: there is no usable SSO session. | Treat the user as not authenticated. |
| `interaction_required` | With `prompt=none`: there is a session, but your `client_id` is not in the catalog. | Do the same as for `login_required`. Review the catalog registration. |
| `invalid_request` | `prompt` combines `none` with another value, or `max_age` is malformed. | Fix the request. |
| `access_denied` | On the QR-code login: the user did not present the credential in time (120 seconds by default). Or, in a tenant with SSO, the login was not completed in the browser that started it. The causes are blocked cookies or a login completed from another browser. The Verifier gives neither the `code` nor the SSO session. | Treat it as a failed login and offer a retry. |

`error_description` is a fixed English text (e.g. `max_age must be a non-negative integer`). It is for information only: do not show it to the user as is.

`iss` (RFC 9207) is the `issuer` that the tenant's Verifier discovery publishes (`/.well-known/openid-configuration`). If your application works with several authorization servers, compare it with that `issuer` to detect mix-up attacks. If not, you can ignore it.

A request can fail validation of the client, the registered `redirect_uri` or the request object. In that case, the Verifier responds with its own error and **never** redirects to your `redirect_uri`. An unknown `client_id` receives an HTTP 400 error. An unregistered `redirect_uri` or an inconsistent request object receives the Verifier's error page.

??? question "Troubleshooting"

    | Symptom | Likely cause | Resolution |
    |---|---|---|
    | Your application always shows the QR code (or receives `interaction_required`) | Your `client_id` is not in the catalog, or does not match exactly (case included) | Ask the EUDIStack team to add it and check the `client_id` in the request |
    | Your application shows the QR code even though the user just signed in to another one (or receives `login_required`) | SSO is not enabled for the tenant. Or its Verifier's host is not under the configured root domain and the browser does not send the cookie | Ask the EUDIStack team to review the tenant's SSO configuration |
    | The user gets in without the QR code but your application denies access | Their credential does not have the power your application requires | Expected behaviour: the tenant administrator must issue them a credential with that power |
    | After denying access, the application enters a redirect loop | On denial, the application starts the login again, which gets in again without the QR code | On denial, show an access denied message. Do not restart the login |
    | `invalid_request: state already in use` | Your application reuses a `state` from a QR-code login in progress | Generate a random `state` for every request |
    | The user logged out in another application and is still signed in to yours | You have no `backchannel_logout_uri`, or your application is in one of the cases of the [current limitation](#3b-the-user-logs-out-in-another-application) | Publish the `backchannel_logout_uri` and use a short local session |
    | Users have to scan the QR code more often than expected | The session expired from inactivity, or some application sends `prompt=login` or a short `max_age` | Review the [session duration](#session-duration) and your request parameters |

??? warning "Security considerations"
    - **Session cookie.** Its name is `__Secure-sso-<tenant>`. The Verifier issues it with `Secure`, `HttpOnly`, `SameSite=Lax` and `Domain=<tenant root domain>`. It is an opaque 256-bit identifier, not a JWT: it contains no user or credential data. Only the Verifier manages it. Your application never reads or modifies it.
    - **Login binding cookie.** When it shows the QR code, the Verifier also issues `__Host-sso-tx`. Its attributes are `Secure`, `HttpOnly`, `SameSite=Lax` and no `Domain` (only for the Verifier's host). Its lifetime is 10 minutes. The cookie binds the login to the browser that started it. The Verifier only creates the SSO session and gives the `code` to that browser. Thus someone who observes the login from outside cannot take it over. Your application does not manage this cookie either.
    - **Tenant isolation.** The Verifier never reuses an SSO session of one tenant in another, even if they share a browser. In that case, the login shows the QR code (with `prompt=none`, the Verifier responds `login_required`).
    - **Reuse requires a validated request.** The Verifier checks the client, the registered `redirect_uri` and the scope. If there is a request object, it also checks its signature. Only then does it decide whether to reuse the session. Thus a malformed request never obtains a `code` through SSO.
    - **One application's errors do not affect the others.** Your application may not be in the catalog. It may send a malformed request. In both cases, the user's SSO session stays intact for the rest.
    - **SSO does not grant access by itself.** Getting in without the QR code does not mean being authorised: always check the powers in the token in your backend.

---

## Reference

### id_token contents

In a tenant with SSO enabled, the `id_token` includes the `sid` claim on **every** login. It includes it both on the first one, with the QR code, and on those that reuse the session. The claims relevant to SSO:

```json
{
  "iss": "https://myorganisation.eudistack.net/verifier",
  "sub": "john.smith@company.com",
  "aud": "management-portal",
  "sid": "lB5MkWLQFqqjC46kaVZaPc2Hj8hfmJSdmDusGH6FV2k",
  "auth_time": 1715000000,
  "acr": "0",
  "power": [ { "type": "domain", "domain": "MYORGANISATION", "function": "Support", "action": ["Read"] } ]
}
```

| Claim | Meaning |
|---|---|
| `sid` | Identifies the shared SSO session. Every application that uses the session receives the same value, also the one of the first login. It is the same value that the `logout_token` carries. **Treat it as a secret**: today it matches the value of the SSO session cookie. Do not expose it in URLs, logs or the browser. |
| `auth_time` | The time of the credential login. It does not change on logins that reuse the session. |
| `acr` | Always `"0"`: the Verifier does not declare a level of assurance in the `id_token`. |
| `power` | The mandate's powers. See [Step 2](#step-2-authorise-with-the-powers-in-the-token). |

### logout_token contents

The request your `backchannel_logout_uri` receives:

```http
POST /backchannel-logout
Host: management.myorganisation.eudistack.net
Content-Type: application/x-www-form-urlencoded

logout_token=eyJ...
```

The decoded `logout_token`:

```json
{
  "iss": "https://myorganisation.eudistack.net/verifier",
  "aud": "management-portal",
  "sid": "lB5MkWLQFqqjC46kaVZaPc2Hj8hfmJSdmDusGH6FV2k",
  "iat": 1715003600,
  "exp": 1715003720,
  "jti": "5b0c6e2a-8d1f-4a7e-9c3b-2f6d1e8a4b90",
  "events": { "http://schemas.openid.net/event/backchannel-logout": {} }
}
```

### Session duration

The SSO session expires as soon as it reaches **either** of these two limits. The EUDIStack team can adjust the defaults of each tenant within the range, if you ask them:

| Limit | Default | Configurable range |
|---|---|---|
| Absolute lifetime | 8 hours from login | 1 h – 24 h |
| Inactivity | 30 minutes without use | 5 min – 60 min |

After expiry, the login shows the QR code again (and `prompt=none` receives `login_required`). Your application must be ready for this at any time, not only on the first access of the day.

---

## Next steps

- Review the credential login of your application: [Login in your application](../verifier/login-app.en.md).
- See the endpoints and the tokens in the [Verifier API reference](../api-reference/verifier.en.md).
