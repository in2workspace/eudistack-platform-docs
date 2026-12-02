# Integrate with the Verifier

The EUDIStack Verifier is an OpenID Connect identity provider. Your users log in with a verifiable credential from their wallet, without a username or password. The Verifier checks the credential and gives your system an ID Token with the verified attributes.

Your system never talks to the wallet. You integrate a standard OIDC provider.

The Verifier also issues tokens for your systems, with no person present: this is M2M authentication.

---

## Choose how to integrate

```mermaid
flowchart TD
    Q1{"Who authenticates?"} -->|"A person"| Q2{"Do your applications already use<br/>their own IdP?<br/>(Keycloak, Okta, Entra ID…)"}
    Q1 -->|"A system, with no person"| C["C. M2M<br/>with a machine credential"]
    Q2 -->|"No"| A["A. Login in your application<br/>your application is an OIDC client of the Verifier"]
    Q2 -->|"Yes"| B["B. Your IdP as broker<br/>the Verifier is an external provider of your IdP"]
```

| Path | For whom | What you do |
|---|---|---|
| **[A. Login in your application](login-app.en.md)** | A web application, a SPA or a mobile application with no IdP of its own. | Your application is an OIDC client of the Verifier. It validates the ID Token and opens its own session. |
| **[B. Your IdP as broker](idp-broker.en.md)** | An organization whose applications already log in with its IdP. | You register the Verifier as an external identity provider in your IdP. You link each login to the user's account in your IdP. Your applications do not change. |
| **[C. M2M](m2m.en.md)** | A system that calls the EUDIStack APIs with no person present. | Your system requests a token from the Verifier with its machine credential and its private key. |

If you have your own IdP, choose path B. Your IdP controls the session, the roles and the account linking in a single place.

---

## Client registration (paths A and B)

Registration is not self-service. The EUDIStack team does it for each application or IdP and for each environment: first in testing and, when you finish, in production. Path C does not need client registration: see [M2M](m2m.en.md).

**1. Send the data.** [Contact support](../../support.en.md) with this information:

| Data | Example | What it is for |
|---|---|---|
| Application name | `Supplier portal` | The Verifier sends it to the user's wallet in the credential request. |
| Client type | Confidential | With a server or IdP: confidential. Browser or mobile only: public. See [Client types](login-app.en.md#client-types). |
| `redirect_uri` | `https://portal.empresa.example/oidc/callback` | The exact address, with HTTPS, where the user returns with the code. You can give more than one. |
| `post_logout_redirect_uri` | `https://portal.empresa.example/` | Where the user returns after logout. |
| URL of your public keys (JWKS) | `https://portal.empresa.example/.well-known/jwks.json` | Only for a confidential client. The Verifier uses it to check the signature of your `client_assertion`. |
| Credential you request | LEARCredentialEmployee | Defines the scope of your login. |
| Environment | Testing | You request the production registration separately. |

**2. Receive the response.** The team sends you:

- Your `client_id`. Each environment registers it separately: the registration of one does not work in the other.
- The **discovery** address of your tenant: `https://<tenant>.stg.eudistack.net/verifier/.well-known/openid-configuration` in testing and `https://<tenant>.eudistack.net/verifier/.well-known/openid-configuration` in production. It gives all the endpoints and the public keys of the Verifier.

!!! info "No shared secrets"
    A confidential client authenticates with its own private key (`private_key_jwt`, RFC 7523). The key never leaves your server. The Verifier does not give out a `client_secret`. If you change your key, publish it in your JWKS with a new `kid`: you do not need to change the registration.

---

## Which credential the user presents

The examples in this section use the **LEARCredentialEmployee**: the employee credential that an organization issues to its staff. It contains the person's data (`mandatee`), the data of their organization (`mandator`) and their powers (`power`). The flow is the same with any other credential: the scope and the attributes change. See [the ID Token attributes](login-app.en.md#step-3-read-the-attributes).

---

## More

- [SSO between applications of the same tenant](../guides/sso-multi-app.en.md): the user presents their credential once and enters the other applications without doing it again.
- [Verifier API reference](../api-reference/verifier.en.md): endpoints, tokens and errors.
