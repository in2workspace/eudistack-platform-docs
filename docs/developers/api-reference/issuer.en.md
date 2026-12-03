# Issuer API reference

The EUDIStack issuer APIs for the systems that integrate with it: issue attestations, query what was issued, revoke it and check its status. This page publishes the contract of each API, the same for every customer. Step-by-step usage is in [Integrate with the Issuer](../issuer/index.en.md).

[:material-book-open-variant: **Integrate with the Issuer**](../issuer/index.en.md){ .md-button .md-button--primary }
[:material-key: M2M authentication](../issuer/authentication.en.md){ .md-button }

## Before you start

| | |
|---|---|
| Base address | `https://<tenant>.eudistack.net/issuer` in production and `https://<tenant>.stg.eudistack.net/issuer` in the test environment, for example `https://sandbox.stg.eudistack.net/issuer`. Contract paths are relative to it. |
| Authentication | `Authorization: Bearer <access_token>`. Your tenant's Verifier issues the token to your system, authenticated with its machine credential (see [M2M authentication](../issuer/authentication.en.md)). Status lists need no authentication. |
| Tenant | Derived from the address. Do not send a tenant header. |
| Authorization | Decided by the powers of the credential you authenticate with. |
| Errors | `application/problem+json` (RFC 9457). `type` is a stable code; each contract response lists its own. |

## Status of each API

| API | What it is for | Status |
|---|---|---|
| [Issuance](#issuance-api) | Issue an attestation and renew its offer while it is a draft. | Available. `direct` with types bound to the holder's wallet: coming soon. |
| [Query](#query-api) | List what was issued, search by the person and get the detail of an issuance. | Available. |
| [Revocation](#revocation-api) | Revoke a valid attestation. | Available. |
| [Catalog](#catalog-api) | Read the types your tenant issues, their configuration and their search identifiers. | Available, read only. |
| [Status lists](#status-lists) | Publish the revocation status for verifiers. | Available. |

The contracts describe what is deployed in the `stg` environment.

---

## Issuance API

[:material-book-open-variant: Guide: Issue and deliver](../guides/issuance-api.en.md){ .md-button }
[:material-download: Download OpenAPI](openapi/issuer-issuance.yaml){ .md-button download="issuer-issuance.yaml" }

<swagger-ui src="openapi/issuer-issuance.yaml"/>

---

## Query API

[:material-book-open-variant: Guide: Query](../guides/query-api.en.md){ .md-button }
[:material-download: Download OpenAPI](openapi/issuer-query.yaml){ .md-button download="issuer-query.yaml" }

<swagger-ui src="openapi/issuer-query.yaml"/>

---

## Revocation API

[:material-book-open-variant: Guide: Revoke](../guides/revocation-api.en.md){ .md-button }
[:material-download: Download OpenAPI](openapi/issuer-revocation.yaml){ .md-button download="issuer-revocation.yaml" }

<swagger-ui src="openapi/issuer-revocation.yaml"/>

---

## Catalog API

[:material-book-open-variant: Guide: Which identifiers your tenant has](../guides/query-api.en.md#which-identifiers-your-tenant-has){ .md-button }
[:material-download: Download OpenAPI](openapi/issuer-catalog.yaml){ .md-button download="issuer-catalog.yaml" }

<swagger-ui src="openapi/issuer-catalog.yaml"/>

---

## Status lists

[:material-download: Download OpenAPI](openapi/issuer-status-lists.yaml){ .md-button download="issuer-status-lists.yaml" }

<swagger-ui src="openapi/issuer-status-lists.yaml"/>

---

## OID4VCI endpoints

The endpoints that the wallet uses to collect the attestation (offer, authorization, token, nonce, credential and notification) follow [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html). An integrating system does not call them. The exact addresses of each tenant are published in the issuer metadata:

```text
https://<tenant>.eudistack.net/.well-known/openid-credential-issuer/issuer
```
