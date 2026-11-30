# Developer documentation

EUDIStack is a multi-tenant SaaS platform to issue, custody and verify digital attestations compliant with eIDAS 2.0. This section is for the teams that integrate their systems with EUDIStack. Choose what you want to integrate:

<div class="grid cards" markdown>

-   :material-certificate-outline: [**Issue attestations**](issuer/index.en.md)

    Your backend issues attestations with the Issuer, delivers them to the holder, queries their status and revokes them. Start with the [overview](issuer/index.en.md) or go to the [quickstart](issuer/quickstart.en.md).

-   :material-login: [**Log in with a credential**](guides/oidc-idp.en.md)

    Your application uses the Verifier as an OIDC provider: the user logs in by presenting a credential from their wallet. Also [SSO across applications](guides/sso-multi-app.en.md) and [SCIM](guides/scim-provisioning.en.md).

-   :material-wallet-outline: [**Wallet**](api-reference/wallet-ebw.en.md)

    Server-side APIs of the European Business Wallet.

-   :material-book-open-page-variant: [**Concepts**](concepts/index.en.md)

    The protocols EUDIStack is based on: OID4VCI, OID4VP, SD-JWT VC, DPoP and multi-tenant. Useful as a reference; you do not need them to start.

</div>

---

## Environments

Test your integration in the [sandbox](getting-started/sandbox.en.md) before you move to your production tenant. Each tenant has its own address:

| Environment | Tenant address | Example |
|---|---|---|
| Test (`stg`) | `https://<tenant>.stg.eudistack.net` | `https://sandbox.stg.eudistack.net` |
| Production | `https://<tenant>.eudistack.net` | `https://company.eudistack.net` |

## Something not working?

Check the [developer troubleshooting](troubleshooting.en.md): it covers the most common errors with their cause and their solution.

!!! eudistack "EUDIStack is SaaS"
    You do not need to deploy anything. We work in managed mode: you integrate your systems with our APIs and we operate the platform. If you need an isolated environment, we provision a **dedicated tenant** with its own URLs, database and configuration.
