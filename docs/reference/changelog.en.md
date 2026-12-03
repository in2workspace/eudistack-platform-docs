# Changelog

Here you will find a summary of the most relevant new features and improvements in the EUDIStack platform, organized by version and component. If you need the full technical detail for each component, you can consult the individual changelogs on GitHub.

---

## Platform Components

??? "Issuer"
    === "v.3"
        **Multi-organization platform and advanced issuance**

        The 3.x release series turned the issuer into a robust platform capable of serving multiple organizations simultaneously, with support for demanding enterprise environments and cloud deployments.

        **Main highlights for integrators:**

        - **Multi-organization support (multi-tenant):** The platform can now manage multiple organizations in a fully isolated way. Each organization has its own data space, configuration and users, with no interference between them.

        - **More complete administration roles:** Three clear access levels have been defined: platform administrator, organization administrator and operational user (LEAR), so each actor has exactly the permissions they need.

        - **Integration with qualified signing services (QTSP):** Organizations can now delegate credential signing to external qualified electronic signature providers, removing the need to manage certificates locally.

        - **Compatibility with the latest standards:** The issuer has been migrated to the VCDM 2.0 credential format and compatibility with SD-JWT and DPoP has been improved, the most current standards in the EUDI ecosystem.

        - **Improved cloud deployment:** Fixes and adjustments for a more reliable deployment in AWS environments, including correct domain resolution in multi-organization setups.

        - **More reliable communications:** Email templates and credential offer flows have been modernized, improving the end-user experience.

        - **Integrated observability:** Distributed tracing (OpenTelemetry) has been added to make diagnostics and monitoring in production easier.

        **New since May 2026 (3.6.9 – 3.16.3):**

        - **Direct credential delivery:** Besides the offer by email (`email`) or on screen (`ui`), the signed credential can be returned directly in the API response (`direct`). Each issuance uses a single delivery mode, and each organization chooses which modes it allows per credential type.

        - **Issuance API changes that require integrations to be adapted:** `POST /api/v1/issuances` accepts a single value in `delivery` and answers `200` with `Location` and one entry in `responses`. `holder_key` is the public JWK itself, with no `jwk` wrapper.

        - **Renew the credential offer:** `POST /api/v1/issuances/{id}/credential-offer` creates a new offer for a pending issuance and voids the previous one.

        - **Issuance queries:** The `GET /api/v1/issuances` listing is now paginated (its response changes), and `POST /api/v1/issuances/search` searches with filters.

        - **Revocation with a reason:** `POST /api/v1/issuances/{id}/revocation` revokes an issuance and records who revoked it and why. Revocation can also be triggered from a message queue. `POST /w3c/v1/credentials/status/revoke` is deprecated.

        - **Power-based authorization:** Issuing, querying and revoking are authorized from the powers in the caller's credential and the organization of each issuance.

        - **Attestation catalog per organization:** New `/api/v1/attestation-catalog` API to enable and configure the types of each organization, including the validity of the credentials. An organization with no catalog configured has no type enabled. `/api/v1/backoffice/credential-catalog` is deprecated.

        - **Signing with your own key:** Besides a qualified signing provider, an organization can sign its credentials with its own key in AWS KMS.

        - **Unattended system-to-system issuance:** API clients authenticated as machines can request issuances without user interaction.

        - **Shared limits and idempotency:** The volume limits per person and per organization and the idempotency of issuances (24 hours) apply the same way on every instance.

        - **Auditing:** Issuances, revocations, queries and signatures produce audit events.

        - **OID4VCI 1.0 Final conformance:** Mandatory PAR, errors in the standard OAuth and OID4VCI format, metadata published as the specification requires and status lists (Token Status List) readable by any conformant reader.

        - **Stronger security:** The signature returned by the qualified signing provider is cryptographically verified, and repeated requests can no longer be replayed across organizations.

        - **Renewed emails:** New design with each organization's branding, sent in the language configured for it.

        - **Supply chain:** Software inventory (CycloneDX SBOM) and license control on every release; dependencies with licenses that are not allowed have been replaced.

---

??? "Verifier"

    === "v.3"

        **Multi-organization verifier with stronger security**

        The 3.x series turned a significant evolution of the verifier, focused on security, compatibility with the latest standards and the ability to serve multiple organizations.

        **Main highlights for integrators:**

        - **Renewed and more maintainable architecture:** The code has been reorganized into well-defined modules, which makes integrations easier and reduces the risk of regressions. It has been upgraded to the latest versions of Java and Spring Boot.

        - **Stronger security at every level:** Multiple layers of protection have been implemented, including improved authentication with PKCE, protection against redirect attacks, IP-based rate limiting, refresh token rotation and HTTP security headers. Cryptographic verification covers SD-JWT, Token Status Lists and RSA and EC algorithms.

        - **Full support for the latest credential standards:** Simultaneous compatibility with VCDM 1.1 and 2.0, support for SD-JWT VC (RFC 9901), DCQL and generic credentials without dependencies on proprietary schemas.

        - **Improved presentation flow:** WebSockets have been replaced by Server-Sent Events (SSE) for the cross-device authentication flow, providing greater stability and compatibility.

        - **Externally configurable visual customization:** The frontend can now be configured and branded (logos, colors, translations) without modifying the verifier code.

        - **Multi-organization cloud deployment:** Compatibility with AWS CloudFront and ALB, including correct routing for deployments with multiple organizations.

        - **API documentation available:** The REST API is now documented with OpenAPI/Swagger.

        **New since May 2026 (3.1.6 – 3.5.2):**

        - **Sign-in with a qualified certificate:** Besides the wallet, an application can offer login with the user's qualified certificate, if its organization enables it.

        - **eIDAS assurance level:** The application can request a level with `acr_values`, and the tokens state the level and the authentication method (`acr`, `amr`). An SSO session is reused only if its method and level are valid for the new login.

        - **SD-JWT presentations require a KB-JWT:** The Verifier rejects an SD-JWT presentation without the holder's proof of possession.

        - **Auditing:** Logins, including machine and certificate logins, produce audit events.

        - **SSO across applications of the same organization:** After presenting the credential once, the other applications reuse the session without asking for it again, even with the wallet on another device. Since 3.4.0 the standard OIDC login is enough, without `prompt=none`. Includes single logout (Single Logout and Back-Channel Logout), fresh authentication with `max_age` and an emergency cut of all the sessions of an organization. See the [SSO across applications](../developers/guides/sso-multi-app.en.md) guide.

        - **Custom domain per organization:** Each organization can use the Verifier from its own domain.

        - **Simpler, safer machine-to-machine clients:** Clients that authenticate with their credential no longer need prior registration, isolation between organizations is enforced in both directions and every attempt, accepted or rejected, is audited.

        - **SD-JWT VC validated against its schema:** The credential is identified by its `vct`, and only the mandatory attributes requested by the DCQL query are required.

        - **More complete OIDC responses:** Every redirect carries `iss` (RFC 9207) and, on errors, `error_description`. The ID Token `auth_time` is the time of the original login.

        - **More reliable QR login:** Shorter QR codes that are easier to scan, a countdown that no longer freezes in the cloud and a return to the calling application when the login times out.

        - **DOME credential compatibility:** DOME credentials in both the previous and the updated format are read at the same time, each one enabled separately.

        - **Privacy in logs:** Personal data and secrets are masked in logs and traces.

        - **Supply chain:** Software inventory (CycloneDX SBOM) and license control on every release; the only GPL-licensed dependency has been removed.

    === "v.2"

        **Stabilization of authentication flows and visual experience**

        Version 2 consolidated the standard authentication flows and improved the visual customization of the verifier.

        **Main highlights:**

        - **More robust authentication flows:** Full implementation of the Authorization Code flow with PKCE, refresh token support, audience validation and nonce validation for verifiable presentations.

        - **Expanded compatibility with credential types:** Support for new enterprise and machine credential types, together with revocation and expiration checks.

        - **Dynamic visual customization:** Logos, favicons and colors configurable per organization, with internationalization support based on the user's browser language.

        - **Accessibility and responsive design improvements.**

    === "v.1"

        **Verifier core features**

        Version 1 introduced the foundational capabilities for decentralized credential verification.

        **Initial features:**

        - Implementation of OpenID Connect and OpenID for Verifiable Presentations (OID4VP).
        - Support for person-to-machine and machine-to-machine authentication.
        - QR code login.
        - Verification of verifiable presentations and credentials, including revocation and signature validation.
        - First version of the login frontend with corporate branding.

---

??? "EUDI Wallet"

    === "v.3"

        **Multi-organization wallet with an optimized mobile experience**

        Version 3 turned the wallet into an application that can adapt dynamically to multiple organizations, with significant improvements in security, accessibility and mobile compatibility.

        **Main highlights for integrators:**

        - **Runtime multi-organization support:** The wallet automatically adapts its configuration, appearance and connections according to the organization, with no need for separate deployments.

        - **Improved iOS experience:** The PWA installation flow has been optimized specifically for Safari on iOS, with improved camera and deep-link support.

        - **WCAG 2.1 AA accessibility:** Visual and screen-reader accessibility improvements have been added.

        - **More reliable presentation and issuance flows:** Improvements in the OID4VP and OID4VCI flows for both same-device and proximity scenarios. The SD-JWT parser has been rewritten in line with the latest RFC 9901.

        - **Stronger cryptographic security:** Master key derivation using PRF and use of the Web Crypto API for all sensitive operations.

        - **Multi-tab stability:** A mechanism has been implemented to avoid conflicts when the wallet is open in multiple tabs at the same time.

        - **Automatic updates:** The Service Worker updates automatically to ensure users always have the latest version.

        **New since May 2026 (3.8 – 3.22):**

        - **Onboarding by invitation:** A system authorized by the organization can give the user a personal onboarding address, usually as a QR code. If the user did not expect it, they can report that it was not them.

        - **Restricted onboarding:** An organization can close open onboarding in the wallet and send users to its own registration page.

        - **Passkey access verified by the service:** In organizations with a server wallet, every passkey registration and sign-in is checked by the service, and the session is bound to that passkey.

        - **The holder key never leaves the device:** With passkey custody, the key is derived on the device every time something is signed, and before presenting it is checked against the credential's key.

        - **Activity history:** Issuances, presentations and deletions with filters and the detail of each event, CSV export and, with a server wallet, sync across devices.

        - **Connected devices:** Editable device name at registration, device revocation and closing their sessions.

        - **An always up-to-date credential list:** On-demand sync, time of the last update, filters by type, issuer and status, and a notice when the status of a credential cannot be checked.

        - **New interface:** Redesigned credentials, sign-in and menu; the scanner moves to its own tab and settings are grouped in a single screen.

        - **More languages:** Automatic translation of the interface into languages not included out of the box, and the powers of each credential are shown in the wallet's language.

        - **"About" section:** Version, support channels, legal documents and open-source licenses.

        - **Better scanning and installation:** The scanner reads QR codes from further away, there is an install guide for Safari on macOS and an "Install" option in Settings.

        - **Display data from the issuer:** Each credential's appearance comes from the issuer metadata, with no catalog bundled in the wallet, and the European PID is recognized.

        - **Safer presentations:** If the revocation status cannot be checked, the credential is no longer treated as valid, and credentials without the power the verifier requires are not offered.

    === "v.2"

        **Consolidation of cryptographic capabilities and customization**

        **Main highlights:**

        - Integrated cryptographic operations via Web Crypto API and IndexedDB.
        - Support for local signature generation (optional).
        - Configurable dynamic branding: logos, colors and favicons per organization.
        - Improvements in PIN entry flows, navigation and camera selection.
        - Improved lifecycle management for credentials and mandates.

    === "v.1"

        **Wallet core features**

        **Initial features:**

        - User login, registration and logout.
        - Decentralized identity (DIDs) and verifiable credentials management.
        - QR scanning and real-time communication.
        - Initial integration with EBSI.
        - Early OIDC flows and wallet-based authentication.

---

??? "Business Wallet"
    === "v.2"

        **Passkey access and keys under the holder's control**

        Version 2 renews registration and access to the server wallet with passkeys verified by the service, and leaves the holder key under the holder's control.

        **Main highlights for integrators:**

        - **Registration and access with a verified passkey:** The service acts as a WebAuthn relying party: the user confirms their email with a code and registers a passkey, which the service verifies on every access. The session is bound to that passkey, and the user is emailed when a new one is added. Every user must register again when upgrading to this version.

        - **Passkey key custody:** The holder key is derived on the holder's device; the service only stores the public data it needs and checks that the key matches when each credential is stored.

        - **Simpler lifecycle:** Credentials go from valid to revoked or expired, both final states; the suspended state is removed, and expired orphan credentials are deleted every day.

        - **Activity history on the server:** The history is stored and synced across the user's devices.

        - **Stronger security:** Errors in the standard format (RFC 9457), allowed origins per organization and per-IP rate limits that are applied correctly behind the proxy and shared across instances.

        - **Access and key auditing:** Every step of registration, access and key management is recorded, never including cryptographic material.

        - **Onboarding by invitation and restricted onboarding (2.3.0):** The service supports onboarding with a personal invitation and lets each organization close open onboarding.

    === "v.1"

        **Multi-organization enterprise backend**

        Version 1 built the Enterprise Business Wallet backend from scratch, with a focus on enterprise security and multi-organization support.

        **Main highlights for integrators:**

        - **Reactive, cloud-ready architecture:** Backend built on Java 25, Spring Boot and WebFlux, with native support for AWS deployments.

        - **Fully isolated multi-organization support:** Each organization has its own data space, with automatic migrations when new organizations are added. Aligned with the same model as the Issuer.

        - **Secure enterprise authentication:** Access via email OTP, JWT tokens with automatic rotation, token reuse detection and passkey management.

        - **Abuse protection:** Rate limiting by IP address and email account, plus HTTP security headers.

        - **Encrypted credential storage:** Wallet credentials are stored encrypted with AES-256-GCM. Their full lifecycle is managed (valid, suspended, revoked, expired) with traceable auditing.

        - **Integrated observability:** Standardized health endpoints, distributed tracing (OTLP) and Prometheus metrics, aligned with the rest of the platform components.

---

## Documentation

??? "Knowledge Base"
    === "2026-11"
        **Step-by-step SSO across applications guide**

        - The [SSO across applications](../developers/guides/sso-multi-app.en.md) guide is reorganised in steps: enabling SSO (with the list of details to send), starting the login, authorising with the powers in the token and logging out.
        - New step **Authorise with the powers in the token**: where the `power` claim arrives, how to read it and what your application must check. The Verifier authenticates, but each application decides who gets in.
        - Reviewed against Verifier 3.4.1: example scope, `sid` as secret data, cases in which the logout notification does not arrive, session replaced after a new login and causes of `login_required` and `access_denied`.
        - The Verifier — Single Sign-On administration guide is retired: the EUDIStack team manages the applications catalog and the session duration.

    === "2026-10"
        **SSO without `prompt=none` (Verifier 3.4.0)**

        - The [SSO across applications](../developers/guides/sso-multi-app.en.md) guide reflects that the standard OIDC login, without `prompt`, already reuses the SSO session: `prompt=none` becomes an optional check.
        - New behaviour table by `prompt`, how to force a fresh authentication (`prompt=login`, `max_age`) and the `invalid_request` error for malformed parameters.
        - Responses at the `redirect_uri` carry `iss` (RFC 9207) and, on errors, `error_description`; also documented in the [A. Login in your application](../developers/verifier/login-app.en.md) guide.

        **Cross-application SSO guide: third parties and logout**

        - The [SSO across applications](../developers/guides/sso-multi-app.en.md) guide now also covers third-party applications integrated with the tenant's Verifier, and includes a requirements table.
        - New **logout (Single Logout)** section: logout started from your application (`/verifier/oidc/logout`) and logout notifications between applications (OIDC Back-Channel Logout), including what happens if your application does not listen for them.
        - Clarifies that **every** application must ask for a silent login first (`prompt=none`), using a full-page redirect rather than an iframe.
        - Guide reorganized and without tabs, so it also reads in full as a PDF.

    === "2026-09"
        **Cross-application SSO guides**

        - New developer guide: [SSO across applications](../developers/guides/sso-multi-app.en.md), how to integrate silent session reuse (`prompt=none`) between several applications in the same tenant.
        - New administration guide Verifier — Single Sign-On, managing the eligible applications catalog and the session duration (retired in 2026-11).

    === "2026-07"
        **EUDIStack Sandbox URL update fix**

        - The Sandbox domain has been updated to sandbox.stg.eudistack.net (the old domain, sandbox-stg.eudistack.net, was still in use).

        **English guides now available**

        - The user guides (EUDIW Wallet and Business Wallet) and the administrator guides (Issuer Portal) are now fully available in English, in addition to Spanish.
        - You can switch between Spanish and English at any time from the language selector in the header.
