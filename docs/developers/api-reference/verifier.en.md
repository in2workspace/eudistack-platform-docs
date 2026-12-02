# Verifier API reference

The Verifier is an OpenID Connect provider. Its contract is the OpenID Connect and OAuth 2.0 contract: it has no API of its own for integrators. This page summarizes the endpoints, the grants and the tokens. For step-by-step use, see [Integrate with the Verifier](../verifier/index.en.md).

[:material-book-open-variant: **Integrate with the Verifier**](../verifier/index.en.md){ .md-button .md-button--primary }
[:material-key: M2M authentication](../verifier/m2m.en.md){ .md-button }

## Before you start

| | |
|---|---|
| Discovery | `https://<tenant>.eudistack.net/verifier/.well-known/openid-configuration` in production and `https://<tenant>.stg.eudistack.net/verifier/.well-known/openid-configuration` in the test environment. All endpoints and keys come from it. |
| Client authentication | `private_key_jwt` (RFC 7523) for a confidential client and none for a public client. In M2M, `private_key_jwt` with the machine credential. |
| Tenant | EUDIStack derives it from the address. Do not send a tenant header. |
| Token signature | `ES256` (EC P-256), with the keys from the `jwks_uri`. |
| Errors | The OAuth 2.0 errors (RFC 6749 §5.2), in JSON. See [Errors](#errors). |

---

## Endpoints you use

| Endpoint | Path | What it is for | Guide |
|---|---|---|---|
| Discovery | `/verifier/.well-known/openid-configuration` | Endpoints, keys and capabilities of the Verifier. | All |
| `authorization_endpoint` | `/verifier/oidc/authorize` | Starts the credential login. | [Login in your application](../verifier/login-app.en.md), [Your IdP as a broker](../verifier/idp-broker.en.md) |
| `token_endpoint` | `/verifier/oidc/token` | Redeems the code, renews with the Refresh Token and issues M2M tokens. | [Login in your application](../verifier/login-app.en.md), [Your IdP as a broker](../verifier/idp-broker.en.md), [M2M authentication](../verifier/m2m.en.md) |
| `jwks_uri` | `/verifier/oidc/jwks` | Public keys to validate the tokens. EC P-256, `ES256`. | [Login in your application](../verifier/login-app.en.md) |
| `end_session_endpoint` | `/verifier/oidc/logout` | Closes the session (OpenID Connect RP-Initiated Logout). Requires `id_token_hint`. | [Login in your application](../verifier/login-app.en.md) |

The discovery also publishes `userinfo_endpoint`, `revocation_endpoint`, `introspection_endpoint` and `device_authorization_endpoint`. They are not documented for integration: do not depend on them. Read the attributes from the ID Token.

---

## `token_endpoint` grants

| `grant_type` | What it is for | Client authentication |
|---|---|---|
| `authorization_code` | Redeem the login code. | `private_key_jwt` (confidential client) or none (public client). Always with PKCE `S256`. |
| `refresh_token` | Renew the session. | The same as in the redemption. |
| `client_credentials` | Token for a system (M2M). | `private_key_jwt` with the presentation of the machine credential in `vp_token`. No client registration. |

---

## Tokens

| Token | Format | Lifetime |
|---|---|---|
| ID Token | JWT signed in `ES256` | 60 seconds |
| Access Token | JWT signed in `ES256` | 15 minutes (`expires_in: 899`) |
| Refresh Token | Opaque, single use | 12 hours |

The discovery announces `RS256` in `id_token_signing_alg_values_supported`, but the Verifier signs in `ES256`. Configure `ES256` in your library.

The ID Token attributes with the LEARCredentialEmployee are in [Read the attributes](../verifier/login-app.en.md#step-3-read-the-attributes).

---

## Errors

The `token_endpoint` responds with the OAuth 2.0 errors (RFC 6749 §5.2) in JSON: `{"error": "invalid_grant"}`, `{"error": "invalid_client"}`… The login errors return to your `redirect_uri` with `error` and `state`, except when the `client_id` or the `redirect_uri` is not valid: then the Verifier shows its error page.

Each guide gives the common cases and what to do:

- [Login errors](../verifier/login-app.en.md#errors)
- [M2M errors](../verifier/m2m.en.md#errors)
