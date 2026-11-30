# Query API

Query from your backend what your organization has issued: the detail of an issuance by its identifier and the list of what was issued. Without going through the Administration Portal.

[:material-file-document: **Query OpenAPI contract**](../api-reference/issuer.en.md#query-api){ .md-button .md-button--primary }
[:material-cog-transfer: Issuance API](issuance-api.en.md){ .md-button }

??? tip "When to use this guide"
    - You need to know the status of an attestation you issued, for example before revoking it.
    - You want to feed your own systems with what was issued.

??? info "Prerequisites"
    - An `access_token` from the Verifier, obtained with your system's machine credential, as in [step 1 of the Issuance API](issuance-api.en.md#step-1-get-the-access-token).
    - The `Onboarding · Execute` power in your tenant's domain. You see your organization's issuance processes; the tenant administrator sees the whole tenant.

This guide describes what the API does today. What comes in later versions is at the end, in [Coming in later versions](#coming-in-later-versions).

---

## Issuance detail

`GET /issuer/api/v1/issuances/{id}`

`{id}` is the issuance process identifier: the one the issuance returns in the `Location` header, or the `procedure_id` from the listing.

```http
GET /issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90 HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

```json
{
  "procedure_id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
  "credential_configuration_id": "learcredential.employee.w3c.4",
  "lifeCycleStatus": "VALID",
  "email": "maria.garcia@company.example",
  "credential": { "...": "attestation data" }
}
```

| Field | Description |
|---|---|
| `procedure_id` | Issuance process identifier. |
| `credential_configuration_id` | Attestation type. |
| `lifeCycleStatus` | Process status. See [Statuses](#issuance-process-statuses). |
| `email` | Email of the holder, or of the person responsible for a machine attestation. |
| `credential` | Attestation data, including its validity dates. |

Every access to the detail is logged, because it returns personal data. Request it only when you need the attestation data.

A process that does not exist and one outside your scope get the same response: 404 `issuance_not_found`.

### Issuance process statuses

| Status | Meaning |
|---|---|
| `DRAFT` | Issuance created; the holder has not collected the attestation yet. |
| `WITHDRAWN` | Issuance withdrawn before the holder collected it. |
| `ISSUED` | Attestation delivered with a future validity start date. |
| `VALID` | Attestation in force. It is the only one that can be revoked. |
| `REVOKED` | Attestation revoked. This is final. |
| `EXPIRED` | Attestation expired. |
| `ARCHIVED` | Process finished and archived. |

---

## List what was issued

`GET /issuer/api/v1/issuances`

Returns **all** the issuance processes in your scope in a single response, from the most recent change to the oldest and in every status. The listing does not include the attestation data: to see it, request the detail.

!!! warning "No filters or pagination"
    The listing accepts no parameters. If you send any, for example `limit`, `status` or a person identifier, it is ignored and you still receive your whole scope. Do not treat that response as a filtered result. For a specific process, request its detail with the identifier you stored when issuing.

```json
{
  "credential_procedures": [
    {
      "credential_procedure": {
        "procedure_id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
        "organization_identifier": "VATES-B00000000",
        "credential_type": "learcredential.employee.w3c.4",
        "status": "VALID",
        "subject": "María García López",
        "created_at": "2026-10-01T09:10:02Z",
        "expires_at": "2027-10-01T09:12:44Z",
        "updated": "2026-10-01T09:12:44Z"
      }
    }
  ]
}
```

| Field | Description |
|---|---|
| `procedure_id` | Issuance process identifier. |
| `organization_identifier` | Organization the process belongs to. |
| `credential_type` | Attestation type. |
| `status` | Process status. Same values as `lifeCycleStatus` in the detail. |
| `subject` | Holder name. |
| `created_at` | Process creation date. |
| `expires_at` | End of the attestation validity. |
| `updated` | Date of the last change of the process. |

---

## Errors

Errors are returned as `application/problem+json` (RFC 9457). Base your logic on `type`, not on `title` or `detail`.

| HTTP | `type` | Cause | What to do |
|---|---|---|---|
| 400 | `BAD_REQUEST` | `{id}` is not a UUID. | Fix the identifier. |
| 401 | `invalid_token`, `authentication_error` | The token is missing, invalid or expired. | Request a new token. |
| 403 | `insufficient_permission` | Your credential's powers do not allow queries. | Check the powers of the machine credential. |
| 404 | `issuance_not_found` | The process does not exist or is outside your scope. | Check the identifier. |
| 429 | `rate_limited` | The volume limit was exceeded: 300 requests per minute and organization for systems. | Wait as indicated by `Retry-After`. |
| 500 | `INTERNAL_SERVER_ERROR` | Internal error. | Retry later. |

??? warning "Security considerations"
    - The detail returns personal data of the holder. Request it only when you need it and do not keep it longer than necessary.
    - Do not put personal data in the URL, such as a national ID or an email: it stays in the logs of servers and intermediate proxies.

---

## Coming in later versions

These features are defined but not deployed yet. Do not build on them until this guide describes them as available:

- **Listing filters and pagination**: by life-cycle status (`life_cycle_status`) and by attestation type, with `limit` and `cursor`.
- **Search by a person identifier**, such as a national ID or a registration number, and **search by name**. It will be a `POST` request with the identifier in the **body**, never in the URL.
- **More fields** in the listing and the detail.

---

## Full reference

The Query API contract, with its fields, responses and error codes, is in the [Issuer API reference](../api-reference/issuer.en.md#query-api).
