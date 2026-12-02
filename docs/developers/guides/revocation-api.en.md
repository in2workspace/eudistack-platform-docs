# Revoke

Revoke from your backend an attestation that your organization issued, before it expires: because someone leaves, the data was wrong or the information was compromised. Without going through the Administration Portal.

[:material-file-document: **Revocation OpenAPI contract**](../api-reference/issuer.en.md#revocation-api){ .md-button .md-button--primary }
[:material-magnify: Query](query-api.en.md){ .md-button }

??? tip "When to use this guide?"
    - Your system knows when an attestation stops being valid: an employee leaves, a professional deregisters, data is corrected.
    - You want to revoke from your own processes, with automatic retries.

??? info "Prerequisites"
    - An `access_token` from the Verifier, obtained with your machine credential. See [M2M authentication](../issuer/authentication.en.md).
    - The `Onboarding · Execute` power of your tenant. With the organization power you revoke the attestations of your organization; with the tenant power, those of the whole tenant. See [the power of your credential](../issuer/access.en.md#the-power-of-your-credential).
    - The issuance process identifier of the attestation: the one the issuance returned in `Location`, or the `id` that the [Query API](query-api.en.md) gives you.

!!! abstract "In summary"
    1. **[Find the identifier](#step-1-find-the-identifier)** of the issuance process, if you did not store it.
    2. **[Revoke the attestation](#step-2-revoke-the-attestation)** with an internal reason.
    3. **[Retry without fear](#retries)**: a repeated revocation has no effect.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant App as Your system
    participant I as Revocation API
    participant L as Status list
    participant T as Holder

    App->>I: POST /issuer/api/v1/issuances/{id}/revocation<br/>{ reason }
    I->>I: Checks powers, scope and status
    I->>L: Marks the attestation as revoked
    I->>T: Email notice, without the reason
    I-->>App: 204
```

- Marks the attestation as revoked in its **status list**: from that moment, any verifier rejects it.
- Moves the issuance process to `REVOKED`.
- Notifies the holder by email, **without the reason**.
- It is **irreversible**. To give the attestation again, make a new issuance.

Only an attestation in `VALID` status can be revoked. An `ISSUED` one, whose validity has not started yet, can be revoked when it changes to `VALID`.

---

## Step 1: Find the identifier

Store the identifier that the issuance returns in `Location`: it is how you revoke later. If you do not have it, look for it with the [Query API](query-api.en.md): in the listing with the filter `life_cycle_status=VALID`, or with the search by the person. Revoke only the processes in `VALID` status.

---

## Step 2: Revoke the attestation

`POST /issuer/api/v1/issuances/{id}/revocation`

The body has a single required field, `reason`: the reason, in free text of up to 280 characters. It is internal: it stays in the audit trail and is never sent to the holder.

```http
POST /issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90/revocation HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
Content-Type: application/json

{ "reason": "Employee left the company" }
```

```http
HTTP/1.1 204 No Content
```

The response has no body. If you query the [detail](query-api.en.md#issuance-detail), the process is in `REVOKED`.

---

## Retries

Revocation is safe to retry without an idempotency header:

| Situation | Response | What to do |
|---|---|---|
| You revoke an attestation that is already revoked, for example when you repeat the request after you lose the response | 409 `already_revoked`. No effect is repeated, not even the notice to the holder. | Treat it as success. |
| Two requests revoke the same attestation at the same time | Only one applies; the other gets `already_revoked`. | Treat it as success. |
| The status list is not available | 503 `status_list_unavailable`. Nothing changed: the attestation is still `VALID`. | Wait as indicated by `Retry-After` and retry. |

---

## Errors

Errors are returned as `application/problem+json` (RFC 9457). Base your logic on `type`, not on `title` or `detail`.

| HTTP | `type` | Cause | What to do |
|---|---|---|---|
| 400 | `BAD_REQUEST` | `{id}` is not a UUID, or `reason` is missing or is longer than 280 characters. `violations` gives the field. | Fix the request. |
| 401 | `invalid_token`, `authentication_error` | The token is missing, invalid or expired. | Request a new token. |
| 403 | `insufficient_permission` | Your credential's powers do not allow revocation. | Check the powers of the machine credential. |
| 404 | `issuance_not_found` | The process does not exist or is outside your scope. Both cases get the same response. | Check the identifier. |
| 409 | `already_revoked` | The attestation was already revoked. | Treat it as success. |
| 409 | `not_revocable` | The attestation is not `VALID`: draft, withdrawn, validity not started yet, expired or archived. | Nothing to revoke. If its validity has not started, revoke when it changes to `VALID`. |
| 429 | `rate_limited` | The volume limit was exceeded (300 requests per minute and organization for systems). | Wait as indicated by `Retry-After`. |
| 503 | `status_list_unavailable` | The status list could not be marked. Nothing changed. | Wait for `Retry-After` and retry. |

??? warning "Security considerations"
    - Revocation is irreversible: before you call, check that the identifier belongs to the attestation you want to revoke.
    - Do not put personal data in `reason` beyond what is necessary: the reason stays in the audit trail.

---

## Next steps

- Check the process status after you revoke: [Query](query-api.en.md#issuance-detail).
- See all the fields, responses and error codes in the [Revocation API contract](../api-reference/issuer.en.md#revocation-api).
