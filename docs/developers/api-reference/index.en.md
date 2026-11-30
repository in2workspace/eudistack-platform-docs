# API Reference

The EUDIStack public APIs are organized by service. Each one is exposed through OpenAPI 3.0; on each service page you find the links to its documentation and OpenAPI specification available for each environment.

<div class="grid cards" markdown>

-   :material-certificate-outline: [**Issuer API**](issuer.en.md)

    Issuance, query and revocation of attestations, and status lists. Interactive OpenAPI contracts.

-   :material-shield-check: [**Verifier API**](verifier.en.md)

    Presentation requests (OID4VP), credential validation.

-   :material-wallet-outline: [**Wallet (EBW) API**](wallet-ebw.en.md)

    Server-side APIs of the European Business Wallet (key management, devices, etc.).

</div>

## Common conventions

??? info "Conventions that apply to all endpoints"

    - **Authentication**: `Authorization: Bearer <access_token>`. For systems, the Verifier issues the token with the `client_credentials` grant and the machine credential (see [M2M authentication](../issuer/authentication.en.md)).
    - **Tenant**: EUDIStack derives it from the address: `https://<tenant>.eudistack.net` in production and `https://<tenant>.stg.eudistack.net` in the test environment. Do not send a tenant header.
    - **Errors**: `application/problem+json` (RFC 9457). Base your logic on `type`.
    - **Versioning**: in the path (`/api/v1/...`). A breaking change increments the version.
