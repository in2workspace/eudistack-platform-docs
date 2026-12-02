# Sandbox

The **sandbox** is a test tenant, `sandbox`, in the `stg` environment. Use it to test your integration with synthetic data before you move to your production tenant.

## What it includes

- Issuer, Verifier and web wallet in operation.
- The generic EUDIStack attestation types. See the [type catalog](../issuer/catalog.en.md).
- No SLA: it is intended only for development. Data can be deleted.

## Addresses

| Service | Address |
|---|---|
| Issuer | `https://sandbox.stg.eudistack.net/issuer` |
| Verifier | `https://sandbox.stg.eudistack.net/verifier` |
| Web wallet | `https://sandbox.stg.eudistack.net/wallet` |
| Issuer metadata | `https://sandbox.stg.eudistack.net/.well-known/openid-credential-issuer/issuer` |

## How to get access

Access is given to each system with a machine credential of the `sandbox` tenant:

- **To issue, query or revoke**: follow [Prepare access](../issuer/access.en.md). You send us your public key and the data of your organization, and we return your machine credential.
- **To log in with a credential (OIDC)**: your application signs up as a client of the Verifier. See [client registration](../verifier/index.en.md#client-registration-paths-a-and-b).

Write to [support@eudistack.net](mailto:support@eudistack.net) and give your organization, your use case and what you want to integrate.

## Next steps

- [Integrate with the Issuer](../issuer/index.en.md)
- [Quickstart: your first issuance](../issuer/quickstart.en.md)
