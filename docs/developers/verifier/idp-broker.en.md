# Your IdP as a broker

Your applications already log in with your IdP (Keycloak, Okta, Entra ID, Authentik…). You register the Verifier in your IdP as an OpenID Connect **external identity provider**. The user chooses "Log in with credential", presents their credential to the Verifier and returns to your IdP. Your IdP links this login to the user's account and opens its own session.

Your applications do not change: they continue to talk to your IdP. For the Verifier, your IdP is one more confidential client.

[:material-file-document: **Verifier API reference**](../api-reference/verifier.en.md){ .md-button .md-button--primary }
[:material-login: Login in your application](login-app.en.md){ .md-button }

??? tip "When to use this guide?"
    - Your applications already log in with your IdP: Keycloak, Okta, Entra ID, Authentik…
    - You want to offer "Log in with credential" without changing your applications.
    - If your application does not use its own IdP, follow [Login in your application](login-app.en.md).

??? info "Prerequisites"
    - Your IdP, **registered as a confidential client** of the tenant. See [the registration](index.en.md#client-registration).
    - An IdP that supports external OIDC providers with PKCE `S256`, `private_key_jwt` and `ES256` signatures. See [Compatibility by IdP](#compatibility-by-idp).
    - Your users' accounts, already created in your IdP with their email.

!!! abstract "In summary"
    1. **[Request the registration](index.en.md#client-registration)** of your IdP as a confidential client.
    2. **[Configure the external provider](#common-configuration)** with `private_key_jwt`, PKCE and `ES256`.
    3. **[Link each login](#account-linking)** only to accounts that already exist, by email.
    4. **[Apply your access rule](#your-access-rule)** on each login.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant App as Your application
    participant IdP as Your IdP
    participant Verifier as EUDIStack Verifier
    participant Wallet as Wallet

    App->>IdP: Normal OIDC login
    IdP->>Verifier: Redirects to /verifier/oidc/authorize
    Wallet->>Verifier: Presents the credential
    Verifier-->>IdP: Returns with the code
    IdP->>Verifier: Redeems the code (private_key_jwt)
    Verifier-->>IdP: ID Token with the attributes
    IdP->>IdP: Links the login to the user's account
    IdP-->>App: Tokens from your IdP
```

---

## Common configuration

Whatever your IdP is, configure the external provider like this:

| Option | Value |
|---|---|
| Discovery | The discovery address from the registration response. |
| Client ID | The `client_id` from the registration. |
| Client authentication | `private_key_jwt`, signed in `ES256` with a key of your IdP. Publish its public key in the JWKS that you sent in the registration. |
| PKCE | Enabled, `S256`. |
| Scopes | `openid learcredential` |
| Signature validation | Enabled, with the `jwks_uri` from the discovery and `ES256`. |
| Userinfo | Disabled: the attributes come in the ID Token. |
| Automatic user creation | **Disabled.** See [Account linking](#account-linking). |
| Linking | With the account that already exists and has the same email. |

---

## Account linking

Account linking joins the credential login to an account in your IdP. It is the most important security decision of this integration: if you link incorrectly, one person enters another person's account.

### The rules

1. **Link by email.** The ID Token contains `email` and `email_verified: true`. The email comes from the person's credential, signed by their organization. Compare it with the account email, case-insensitive.
2. **Link only to accounts that already exist.** Disable automatic user creation. A login whose email belongs to no account ends on a denial page. This way, only the people that your organization has registered can enter.
3. **Check the organization.** `mandator.organizationIdentifier` must be an organization that you accept. The Verifier accepts the credentials of any trusted issuer of the tenant, not only those of your organization.
4. **Pin the identity on the first login.** Your IdP stores the Verifier's `(iss, sub)` pair in the account. The next logins enter by this pair, not by the email.
5. **Do not let the user link other identities** from their account console. An administrator can unlink an identity when necessary.
6. **Disable the account when the person leaves.** If your organization gives the email of a former employee to someone else, the new person would enter the old account.

### What to do in each case

| Situation | Result |
|---|---|
| There is an account with this email and the organization is accepted | The login is linked and the user enters. |
| There is no account with this email | The login is denied. No account is created. |
| The organization of the credential is not accepted | The login is denied. |
| The account is already linked to another Verifier identity | The login is denied. An administrator examines the case. |
| The person's email changes in their credential | The login enters by the linked `(iss, sub)`. Update the account email if your IdP synchronizes attributes. |

### Your access rule

The linking tells who the person is. Your IdP or your application decides what the person can do: with the groups and roles of your IdP, or with the powers (`power`) in the ID Token. Apply the rule on each login, not only on the first one.

---

## Compatibility by IdP

| IdP | External OIDC provider | `private_key_jwt` | Link only to existing accounts | Status |
|---|---|---|---|---|
| **[Keycloak](#keycloak)** | Yes | Yes | Yes | Partly tested with Keycloak 26.4.0 |
| **[Okta](#okta)** | Yes | Yes, according to its documentation | Yes, according to its documentation | Not tested |
| **[Authentik](#authentik)** | Yes | No, according to its documentation: it authenticates with a secret | Yes | Not available today |
| **[Entra ID](#entra-id)** | Only in Entra External ID | No, according to its documentation: it supports `client_secret_post` and `client_secret_jwt` | Yes | Not available today |

Today the Verifier does not give out client secrets. For this reason, you cannot integrate Authentik and Entra ID yet. If you need one of them, [write to us](../../support.en.md): we consider it for the next version.

---

## Keycloak

!!! note "What is tested"
    - **Tested with Keycloak 26.4.0:** the provider and the login (steps 1, 2, 3, 5, 7 and 8).
    - **Tested with Keycloak 26.x in a real integration in the testing environment:** `private_key_jwt` with `ES256`, PKCE `S256`, the signature validation and the flow of step 4. That flow links only to accounts that already exist and creates no account. In that integration, the linking uses an account identifier that is not the email, with *Trust Email* off.
    - **Not tested:** the linking by email, *Trust Email* on, and step 6. They follow the Keycloak documentation.

    With another version, the option names can change. Test everything in the testing environment.

1. **Realm key.** In *Realm settings › Keys*, add an `ecdsa-generated` provider with the P-256 curve (`ES256`). Keycloak uses it to authenticate to the Verifier.
2. **Registration.** Send this data, where `<alias>` is the name that you will give to the provider:

    - Key URL: `https://<your-keycloak>/realms/<realm>/protocol/openid-connect/certs`
    - `redirect_uri`: `https://<your-keycloak>/realms/<realm>/broker/<alias>/endpoint`
    - `post_logout_redirect_uri`: `https://<your-keycloak>/realms/<realm>/broker/<alias>/endpoint/logout_response`

3. **Provider.** In *Identity providers*, add *OpenID Connect v1.0*:

    | Field | Value |
    |---|---|
    | Alias | The one in the `redirect_uri`, for example `eudistack` |
    | Discovery endpoint | The discovery address from the registration |
    | Client authentication | *JWT signed with private key* |
    | Client assertion signature algorithm | `ES256` |
    | Client ID | The `client_id` from the registration |
    | Use PKCE | Enabled, method `S256` |
    | Validate signatures | Enabled, with *Use JWKS URL* |
    | Scopes | `openid learcredential` |
    | Trust Email | Enabled |
    | Store tokens | Disabled |
    | Sync mode | *Force*, to update the attributes on each login |
    | Disable user info | Enabled |

4. **First login: link only to existing accounts.** In *Authentication*, create a flow of type *basic flow*, for example `eudistack first login`, with two steps in *Required*:

    - *Detect Existing Broker User*: finds the account with the same email.
    - *Automatically Set Existing User*: links it without asking.

    Select it in the *First login flow override* of the provider. If there is no account with this email, the login ends in an error and Keycloak creates no account.

5. **No self-linking.** In *Realm settings › Login*, disable *User registration* and *Edit username*. In *Realm settings › User registration › Default roles*, remove `manage-account`. Do not assign `manage-account` or `manage-account-links` in another way.

    !!! warning "Links after the first login"
        With `manage-account`, an account can link another identity from the account console or from another application of the realm. Disabling the account console does not prevent it.

6. **Attributes.** In the provider *Mappers*, add an *Attribute Importer* for the organization: claim `mandator.organizationIdentifier`, attribute `organization_identifier`. This way your access rule can read it.
7. **Login of your applications with credential only (optional).** In *Authentication*, create a flow with a single *Identity Provider Redirector* step in *Required*, with the provider alias as *Default Identity Provider*. Select it as *Browser Flow* in *Advanced › Authentication flow overrides* of each application.

    !!! warning "If the realm has other providers"
        The *Identity Provider Redirector* follows the `kc_idp_hint` parameter before the default provider. The party that starts the login can choose another provider and enter without presenting the credential.

8. **Logout.** Use the Keycloak logout: it goes through the Verifier and returns to your application. Delete the session of your application before you redirect: if the Verifier no longer keeps the session, the browser does not return.

---

## Okta

!!! warning "Not tested"
    This configuration comes from the Okta documentation. We have not tested it against the Verifier.

- **Provider.** Add an *Identity Provider* of type *OpenID Connect* with the `client_id` from the registration, the endpoints from the discovery and the scopes `openid learcredential`.
- **Client authentication.** Okta supports `private_key_jwt` to an OIDC IdP (`token_endpoint_auth_method: private_key_jwt`). In the registration, send the URL of the Okta public key and its algorithm.
- **Linking.** *Account Link Policy* set to *Automatic*: Okta finds the account whose user matches the email in the ID Token. *IdP username*: `idpuser.email`.
- **No automatic user creation.** *JIT provisioning* disabled: an email with no account does not enter.

---

## Authentik

!!! info "Not available today"
    According to its documentation, the Authentik OAuth source authenticates with a client secret. Today the Verifier does not give out secrets.

When it is available, the configuration is an *OpenID Connect* source with:

- *User matching mode*: link by email (`email_link`), with the accounts already created.
- *Enrollment flow*: a flow with a deny stage, so that an email with no account does not create an account.
- PKCE `S256`, scopes `learcredential` and no profile URL.

---

## Entra ID

!!! info "Not available today"
    According to the Microsoft documentation, a custom OIDC provider exists only in **Entra External ID** (customer tenants). It supports `client_secret_post` and `client_secret_jwt`, not `private_key_jwt`. Today the Verifier does not give out secrets.

Entra External ID also requires the `email` claim in the ID Token. The Verifier sends it with the LEARCredentialEmployee.

---

??? warning "Security considerations"
    - Do not turn on automatic user creation: an email with no account ends in a denial.
    - Check the organization (`mandator.organizationIdentifier`) on each login.
    - Do not let the user link other identities from their account console.
    - Store the private key of your IdP in its key store. Publish only the public key.
    - Disable the account when the person leaves your organization.

---

## Next steps

- See which attributes the ID Token carries: [Read the attributes](login-app.en.md#step-3-read-the-attributes).
- See the endpoints and the tokens in the [Verifier API reference](../api-reference/verifier.en.md).
- When you finish testing, request [the production registration](login-app.en.md#from-the-testing-environment-to-production).
