# Integrate with the Issuer

The EUDIStack Issuer signs digital attestations on behalf of your organization and delivers them to their holders. Your system uses it through the API, without going through the Issuance Portal or the Administration Portal. This section explains everything you need to integrate it, in the order you will need it.

---

## What you can do

| Operation | What for | API |
|---|---|---|
| **Issue** | Create an attestation for a holder and deliver it by email, as an offer in your application or signed in the response. | [Issue and deliver](../guides/issuance-api.en.md) |
| **Renew the offer** | Give a new offer to a holder who did not collect the attestation in time. | [Issue and deliver](../guides/issuance-api.en.md#renew-the-offer) |
| **Query** | See the status and the data of what was issued. | [Query](../guides/query-api.en.md) |
| **Revoke** | Invalidate a valid attestation, for example when an employee leaves. | [Revoke](../guides/revocation-api.en.md) |

Verifiers check if an attestation is still valid in the **status lists** that the Issuer publishes. Your system does not have to do anything with them: revocation updates them.

---

## How your system fits

```mermaid
sequenceDiagram
    autonumber
    participant S as Your system
    participant V as Your tenant's Verifier
    participant I as Your tenant's Issuer
    participant W as Holder's wallet

    S->>V: Requests a token with its machine credential
    V-->>S: access_token
    S->>I: Issues (Bearer access_token)
    I-->>S: 200 + Location
    I-)W: Offer by email or through your application
    W->>I: Collects the attestation (OpenID4VCI)
    S->>I: Queries or revokes with the Location identifier
```

- Your system identifies itself with a **machine credential** that we issue to you when you sign up. There is no user, no password and no shared secret.
- The **tenant** is your space in EUDIStack. It comes from the address: `https://<tenant>.stg.eudistack.net` in the test environment and `https://<tenant>.eudistack.net` in production. Do not send a tenant header.
- What you can do depends on the **powers** of your machine credential.
- The wallet and the Issuer talk to each other with OpenID4VCI. Your system does not call those endpoints.

---

## The life cycle of an attestation

Each issuance creates an **issuance process** with an identifier. The API returns it in the `Location` header of the response. **Store it with the holder's record**: it is the reference to query, renew the offer and revoke.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> DRAFT: issue with email or ui
    [*] --> VALID: issue with direct
    DRAFT --> VALID: the holder collects it in their wallet
    DRAFT --> ISSUED: collected, future validity
    DRAFT --> WITHDRAWN: withdrawn
    ISSUED --> VALID: validity starts
    VALID --> REVOKED: revoke
    VALID --> EXPIRED: validity ends
    WITHDRAWN --> ARCHIVED
    REVOKED --> ARCHIVED
    EXPIRED --> ARCHIVED
```

| Status | Meaning |
|---|---|
| `DRAFT` | Issuance created. The holder has not collected the attestation yet. You can renew the offer. |
| `ISSUED` | Attestation delivered with a future validity start date. |
| `VALID` | Attestation in force. It is the only status that can be revoked. |
| `REVOKED` | Attestation revoked. This is final. |
| `EXPIRED` | Attestation expired. |
| `WITHDRAWN` | Issuance withdrawn before the holder collected it. |
| `ARCHIVED` | Process finished and archived. |

---

## The three delivery modes

| Mode | What EUDIStack does | When to use it |
|---|---|---|
| `email` | Sends the holder an email with the offer. The holder stores it in their wallet from the email. | The holder is a person and is not in front of your application. |
| `ui` | Returns the offer to you (`credential_offer_uri`). Your application shows it, for example as a QR code. | The holder is using your application at that moment. |
| `direct` | Signs the attestation and returns it in the response, with no wallet involved. | The holder is a machine or an object, such as a service or a product. |

With `email` and `ui`, the holder's wallet proves that it controls its key when it collects the attestation. With `direct`, there is no wallet: the types that require that proof do not accept `direct`. The [type catalog](catalog.en.md) shows which modes each type accepts.

---

## Your journey

1. **[Prepare access](access.en.md)**: generate your key pair and request your machine credential.
2. **[Authenticate](authentication.en.md)**: get an `access_token` from the Verifier, over HTTP or with the [Java SDK](../verifier/m2m.en.md#java-sdk).
3. **[Make your first issuance](quickstart.en.md)** in the sandbox, with `curl`, in a few minutes.
4. **Build your integration** with the guides: [issue and deliver](../guides/issuance-api.en.md), [query](../guides/query-api.en.md) and [revoke](../guides/revocation-api.en.md). The data of each type is in the [catalog](catalog.en.md).
5. **Go to production** with the [API reference](../api-reference/issuer.en.md): errors, retries and rate limits.

!!! info "What these pages describe"
    These pages describe what works today in the test environment (`stg`). When something is defined but not deployed yet, each guide explains how it will be in its "Next version" section.
