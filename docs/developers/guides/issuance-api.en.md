# Issue and deliver

Issue attestations from your backend with a single call and choose how they are delivered to the holder: by email, as an offer in your application or signed in the response.

[:material-file-document: **Issuance OpenAPI contract**](../api-reference/issuer.en.md#issuance-api){ .md-button .md-button--primary }
[:material-rocket-launch: Quickstart](../issuer/quickstart.en.md){ .md-button }

??? tip "When to use this guide?"
    - Your system already knows **when** it must issue an attestation: an employee joins, a professional registers, a course ends.
    - You want to issue from your own processes, without a person going into the Issuance Portal or the Administration Portal.
    - You need to retry safely, without issuing the same attestation twice.

??? info "Prerequisites"
    - An `access_token` from the Verifier, obtained with your machine credential. See [M2M authentication](../issuer/authentication.en.md).
    - The `credential_configuration_id` of each type you will issue, enabled in your tenant, and the data of its `payload`. See the [Type catalog](../issuer/catalog.en.md).

!!! abstract "In summary"
    1. **[Choose the delivery mode](#step-1-choose-the-delivery-mode)**: `email`, `ui` or `direct`.
    2. **[Request the issuance](#step-2-request-the-issuance)** with a new idempotency key.
    3. **Store the identifier** from the `Location` header. With it you query, renew the offer and revoke.
    4. **[Check when the holder collects it](#know-when-the-holder-collects-the-attestation)** with the Query API.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant App as Your system
    participant V as Verifier
    participant I as Issuance API

    App->>V: POST /verifier/oidc/token (client_credentials)
    V-->>App: access_token
    App->>I: POST /issuer/api/v1/issuances<br/>Bearer + X-Idempotency-Key
    I->>I: Checks powers, type and data
    alt delivery = email
        I-->>App: 200 · offer sent to the holder's email
    else delivery = ui
        I-->>App: 200 · credential_offer_uri
    else delivery = direct
        I-->>App: 200 · signed attestation
    end
    Note over App,I: Location: issuance process identifier
```

Each request issues **one** attestation for **one** holder, with **one** delivery mode. The response includes the `Location` header with the process identifier: it is the reference to query it, renew the offer or revoke it later.

---

## Step 1: Choose the delivery mode

The `delivery` field decides what EUDIStack does with the attestation and what the API returns. It takes a single value.

| `delivery` | What EUDIStack does | What the API returns | When to use it |
|---|---|---|---|
| `email` (default) | Sends the holder an email with the attestation offer. | Confirmation of the delivery. | The holder stores the attestation in their wallet from the email. |
| `ui` | Prepares the offer and returns it to you. | `credential_offer_uri`. | Your application shows the offer to the holder, for example as a QR code. |
| `direct` | Signs the attestation and returns it to you, with no wallet involved. | `signed_credential`. | The holder is a machine or a product. |

With `email` and `ui`, the optional `grant_type` field decides how the holder collects the attestation in their wallet: `authorization_code` (default) or `urn:ietf:params:oauth:grant-type:pre-authorized_code`.

Not all types accept all modes. The [catalog](../issuer/catalog.en.md) says which modes each type accepts.

### Open the offer in a specific wallet

With `ui`, the API returns the `credential_offer_uri` with the `openid-credential-offer://` scheme. The holder's device opens it with the wallet registered for that scheme. If there is none, the link does nothing. To open the offer in a specific wallet, for example the EUDIStack web wallet, replace the start of the link. Put the address where that wallet receives offers and keep the rest as is:

| | Link |
|---|---|
| Returned by the API | `openid-credential-offer://?credential_offer_uri=https%3A%2F%2Fsandbox.stg.eudistack.net%2Fissuer%2Foid4vci%2Fv1%2Fcredential-offer%2FpV7DBgfDTXWGfq0mBPMg8Q` |
| Shown to the holder | `https://sandbox.stg.eudistack.net/wallet/protocol/callback?credential_offer_uri=https%3A%2F%2Fsandbox.stg.eudistack.net%2Fissuer%2Foid4vci%2Fv1%2Fcredential-offer%2FpV7DBgfDTXWGfq0mBPMg8Q` |

- Replace only `openid-credential-offer://`. Keep the `?credential_offer_uri=…` query as is: it is already encoded and must not be encoded again.
- If you build the link from the decoded `credential_offer_uri` value, encode it exactly once.
- The EUDIStack web wallet receives offers at `https://<tenant>.eudistack.net/wallet/protocol/callback`. If the holder is not signed in to the wallet, they are asked to sign in before the offer is shown.
- For another wallet, use the address that wallet documents for receiving offers. OID4VCI 1.0 calls it `credential_offer_endpoint` and expects the wallet to publish it in its metadata.
- The result is a regular `https` link: it works as a QR code, a button or in an email, and opens the web wallet even if the holder has no app installed.

=== "JavaScript"

    ```javascript
    const WALLET_OFFER_ENDPOINT = "https://sandbox.stg.eudistack.net/wallet/protocol/callback";

    function toWalletLink(credentialOfferUri) {
      const query = credentialOfferUri.substring(credentialOfferUri.indexOf("?"));
      return WALLET_OFFER_ENDPOINT + query;
    }
    ```

=== "Java"

    ```java
    static final String WALLET_OFFER_ENDPOINT = "https://sandbox.stg.eudistack.net/wallet/protocol/callback";

    static String toWalletLink(String credentialOfferUri) {
        String query = credentialOfferUri.substring(credentialOfferUri.indexOf('?'));
        return WALLET_OFFER_ENDPOINT + query;
    }
    ```

If you [renew the offer](#renew-the-offer), apply the same transformation to the new link.

### The holder key (`holder_key`)

Some types are bound to a key of the holder:

- **Person types**, such as the employee: the wallet provides the key when it collects the attestation. Do not send `holder_key`. These types do not accept `direct`.
- **Machine types** (`learcredential.machine.*`): always send the **public key** of the machine in `holder_key`, as a JWK (RFC 7517), whatever the mode. A machine has no wallet to provide its key.

EUDIStack does not ask for proof that the holder controls the `holder_key` key. If the key includes the private part (`d`), the API responds `invalid_holder_key`.

---

## Step 2: Request the issuance

`POST /issuer/api/v1/issuances`

| Field | Required | Description |
|---|---|---|
| `credential_configuration_id` | Yes | Attestation type, enabled in your tenant. |
| `payload` | Yes | Attestation data. See the [catalog](../issuer/catalog.en.md). |
| `email` | Yes | Email of the holder, or of the person responsible for a machine attestation. |
| `delivery` | No | `email` (default), `ui` or `direct`. |
| `grant_type` | No | Only with `email` and `ui`. See step 1. |
| `holder_key` | Depends on the type | Public key of the holder in JWK. Required for machine types. |
| `organization` | No | `organizationIdentifier` of another organization of your tenant that will own the attestation. Only with the tenant power (`type: organization`, see [the power of your credential](../issuer/access.en.md#the-power-of-your-credential)); with the organization power, `403 insufficient_permission`. By default, the organization of your system. |

Inside `payload` you can give `validFrom` and `validUntil` (ISO 8601) if your tenant's catalog allows you to set the validity of that type. If it does not allow it, EUDIStack ignores the dates and applies the default validity of the type.

=== "email"

    ```http
    POST /issuer/api/v1/issuances HTTP/1.1
    Host: sandbox.stg.eudistack.net
    Authorization: Bearer <access_token>
    X-Idempotency-Key: 7d1c9f3a-2b4e-4c8a-9f10-5e6d7a8b9c01
    Content-Type: application/json

    {
      "credential_configuration_id": "learcredential.employee.w3c.4",
      "delivery": "email",
      "email": "holder@company.example",
      "payload": { "...": "data as in the catalog" }
    }
    ```

    ```http
    HTTP/1.1 200 OK
    Location: https://sandbox.stg.eudistack.net/issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90
    Content-Type: application/json

    { "responses": [ { "channel": "email", "status": 200 } ] }
    ```

=== "ui"

    ```json
    {
      "credential_configuration_id": "learcredential.employee.w3c.4",
      "delivery": "ui",
      "grant_type": "urn:ietf:params:oauth:grant-type:pre-authorized_code",
      "email": "holder@company.example",
      "payload": { "...": "data as in the catalog" }
    }
    ```

    ```json
    {
      "responses": [
        {
          "channel": "ui",
          "status": 200,
          "body": { "credential_offer_uri": "openid-credential-offer://?credential_offer_uri=https%3A%2F%2F..." }
        }
      ]
    }
    ```

=== "direct"

    ```json
    {
      "credential_configuration_id": "learcredential.machine.w3c.3",
      "delivery": "direct",
      "email": "owner@company.example",
      "holder_key": {
        "kty": "EC",
        "crv": "P-256",
        "x": "f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU",
        "y": "x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0"
      },
      "payload": { "...": "data as in the catalog" }
    }
    ```

    ```json
    {
      "responses": [
        {
          "channel": "direct",
          "status": 200,
          "body": { "signed_credential": "eyJzaWdUIjoiMjAyNi0xMS0zMFQxMDo1NDo0Ni45NjQ1Njk3NzZaIiwieDVjIjpb..." }
        }
      ]
    }
    ```

    `signed_credential` is in compact serialization: JWT for `jwt_vc_json` and SD-JWT for `dc+sd-jwt`. With `direct`, the process goes directly to `VALID`, or to `ISSUED` if the validity starts in the future.

**Store the `Location` identifier** with the holder's record in your system: it is the reference to [query](query-api.en.md) or [revoke](revocation-api.en.md) the attestation.

---

## Renew the offer

A credential offer expires after 10 minutes. If the holder did not open it in time, request a new one for the same process, without creating another issuance:

`POST /issuer/api/v1/issuances/{id}/credential-offer`

`{id}` is the process identifier that the issuance returned in `Location`. The request has no body. EUDIStack creates a new offer with the same grant, cancels the previous one and delivers it with the delivery mode of the process:

| Process mode | What it returns |
|---|---|
| `email` | Confirmation that the new offer was sent to the holder's email. |
| `ui` | The new `credential_offer_uri`, in the same form as in the issuance. |

You can renew only while the process is a draft (`DRAFT`), that is, while the holder has not collected the attestation. In any other status, or if the mode is `direct`, the API responds 409 `offer_not_renewable`. A process that does not exist or that is outside your scope gets 404 `issuance_not_found`.

With `ui`, this lets you always show a valid offer: when the offer you show expires, request another one and replace the QR code. When the holder collects the attestation, renewal returns `offer_not_renewable`: stop renewing.

---

## Know when the holder collects the attestation

EUDIStack does not notify your system when the holder collects the attestation. To know it, query the status of the process with the [Query API](query-api.en.md) at regular intervals:

- **Few pending processes**: request the [detail](query-api.en.md#issuance-detail) of each process in `DRAFT` every minute. Stop when it changes to `VALID`, `ISSUED` or `WITHDRAWN`.
- **Many pending processes**: request the [listing](query-api.en.md#list-what-was-issued) every minute with `life_cycle_status=VALID,ISSUED,WITHDRAWN`. It is sorted from the most recent change to the oldest. Go through the pages until the first process whose `updated` is older than your last read. Handle the processes you find before that point.

While the process is in `DRAFT`, the offer expires after 10 minutes: [renew it](#renew-the-offer) if the holder still needs it. Adjust the frequency to the [volume limit](#errors): 300 requests per minute and organization.

---

## Retries and idempotency

Always send the `X-Idempotency-Key` header with a unique value for each issuance, for example a new UUID. In the retries of that same issuance, send the same value. This way you can retry after a network failure or a timeout without issuing twice.

| Situation | Behaviour |
|---|---|
| Same key and same body, after a success | Returns the same response, with the same `Location`, without issuing another attestation. Valid for 24 hours. |
| Same key with a different body | Rejected with 422 `idempotency_key_reused`. |
| Same key while the first request is still in progress | Rejected with 409 `idempotency_in_progress`. Wait and retry. |
| Retry after an error | Processed again: errors are not stored. |

With `direct`, EUDIStack stores the encrypted response for those 24 hours so that it can repeat it. After that, it deletes it.

---

## Errors

Errors are returned as `application/problem+json` (RFC 9457). Base your logic on `type`, which is a stable code, not on `title` or `detail`. A rejected request creates nothing.

```json
{
  "type": "payload_validation_error",
  "title": "Payload validation failed",
  "status": 400,
  "detail": "Payload validation failed for learcredential.employee.w3c.4",
  "violations": [ { "field": "$", "message": "$: required property 'mandatee' not found" } ]
}
```

| HTTP | `type` | Cause | What to do |
|---|---|---|---|
| 400 | `BAD_REQUEST` | A field is missing or has an incorrect format. `violations` says which one. | Fix the request. |
| 400 | `payload_validation_error` | The data does not match the schema of the type. | Fix `payload`. |
| 400 | `unsupported_credential_type` | The type does not exist or is not enabled in your tenant. | Check `credential_configuration_id`. |
| 400 | `invalid_delivery_mode` | `delivery` is not `email`, `ui` or `direct`, or has several values. | Send a single mode. |
| 400 | `invalid_grant_type` | `grant_type` is not one of its two values. | Fix or remove the field. |
| 400 | `invalid_validity` | The end of the validity is not after the start, or it exceeds the maximum duration of the type. | Adjust the dates. |
| 400 | `invalid_holder_key` | The holder key is missing when it is required, is not a valid public key or includes the private part. | Send only the public key. |
| 400 | `unknown_organization` | `organization` is not an organization of your tenant. | Check the identifier. |
| 401 | `invalid_token`, `authentication_error` | The token is missing, invalid or expired. | Request a new token. |
| 403 | `insufficient_permission` | Your credential's powers do not allow this issuance. | Check the powers of the machine credential. |
| 403 | `tenant_mismatch` | The tenant of the address is not the tenant of your credential. | Use your tenant address. |
| 409 | `delivery_mode_not_eligible` | The type or the tenant does not accept that delivery mode. | Use another mode. |
| 409 | `offer_not_renewable` | When you renew the offer: the process is no longer a draft or its mode is `direct`. | Stop renewing. |
| 409 | `idempotency_in_progress` | Another request with the same key is in progress. | Wait and retry. |
| 422 | `idempotency_key_reused` | The same key was sent with a different body. | Use a new key for each issuance. |
| 429 | `rate_limited` | The volume limit was exceeded: 300 requests per minute and organization for systems. | Wait as indicated by `Retry-After`. |
| 500 | `persistence_failed`, `delivery_failed` | Internal error. | Retry later with the same key. |
| 503 | `signing_failed`, `status_list_unavailable`, `wallet_delivery_timeout` | A required service is not available. | Wait for `Retry-After` and retry with the same key. |

??? question "Troubleshooting"

    | Symptom | Probable cause | Resolution |
    |---|---|---|
    | 400 `unsupported_credential_type` | The type is not enabled in your tenant | Check your tenant metadata (see the [catalog](../issuer/catalog.en.md)) and ask to enable it |
    | 400 `invalid_holder_key` with a machine type | `holder_key` is missing | Send the public key of the machine in all modes |
    | 409 `delivery_mode_not_eligible` with `direct` | The type is bound to the holder's wallet | Use `email` or `ui` |
    | 403 `insufficient_permission` when you issue a certification | Your credential does not have the `Certification · Attest` power | Ask your EUDIStack contact for that power |
    | 401 after it worked for some time | The `access_token` has expired (15 minutes) | Request another one and repeat the call |

??? warning "Security considerations"
    - The private key of the machine credential is the identity of your system: store it in a secrets manager, never in the code or the logs. If it is compromised, tell us so that we revoke the credential.
    - Send only the **public** key in `holder_key`. The private key never leaves the device that holds it.
    - With `direct`, treat the signed attestation in the response as personal data of the holder.

---

## Next version

This is defined but not deployed yet:

- **`direct` for the types bound to the holder's wallet**, such as the employee. You will send the public key of the holder in `holder_key` and receive the signed attestation. Today these types respond `409 delivery_mode_not_eligible` with `direct`.

---

## Next steps

- Check the status of what you issued: [Query](query-api.en.md).
- Revoke an attestation when it stops being valid: [Revoke](revocation-api.en.md).
- See all the fields, responses and error codes in the [Issuance API contract](../api-reference/issuer.en.md#issuance-api).
