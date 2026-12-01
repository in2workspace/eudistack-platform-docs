# Query API

Query from your backend what your organization has issued: the detail of an issuance by its identifier and the list of what was issued. Without going through the Administration Portal.

[:material-file-document: **Query OpenAPI contract**](../api-reference/issuer.en.md#query-api){ .md-button .md-button--primary }
[:material-cog-transfer: Issuance API](issuance-api.en.md){ .md-button }

??? tip "When to use this guide"
    - You need to know the status of an attestation you issued, for example before revoking it.
    - You want to feed your own systems with what was issued.

??? info "Prerequisites"
    - An `access_token` from the Verifier, obtained with your machine credential. See [M2M authentication](../issuer/authentication.en.md).
    - The `Onboarding · Execute` power of your tenant. With the organization power you see the processes of your organization; with the tenant power, those of the whole tenant. See [the power of your credential](../issuer/access.en.md#the-power-of-your-credential).

This guide describes what the API does today. The end of the guide, in [Next version](#next-version), shows how it will be.

!!! warning "The shape of the response will change"
    In the next version, the listing and the detail change the name of several fields. For example, `procedure_id` changes to `id` and `lifeCycleStatus` to `life_cycle_status`. It is a breaking change. If you code against this API today, read the response in a single point of your code. Then you can adapt it with little effort. See [Next version](#next-version).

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
    The listing accepts no parameters. If you send any, for example `limit`, `status` or a person identifier, the API ignores it. You still receive your whole scope. Do not treat that response as a filtered result. For a specific process, request its detail with the identifier you stored when issuing.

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

## Next version

This is what is defined for the next version of the API. It is not deployed yet: do not use it until this guide describes it as available.

### Listing with filters and pagination

`GET /issuer/api/v1/issuances?life_cycle_status=VALID,REVOKED&credential_configuration_id=learcredential.employee.w3c.4&limit=50`

| Parameter | Description |
|---|---|
| `life_cycle_status` | One or more statuses, separated by commas. |
| `credential_configuration_id` | Only one attestation type. |
| `limit` | Results per page, from 1 to 200. By default, 50. |
| `cursor` | Value of `next_cursor` from the previous page. |

To go through the whole listing, repeat the request with `cursor` equal to the `next_cursor` you received. Stop when it is `null`.

### Search by the person

`POST /issuer/api/v1/issuances/search`

The person data goes in the **body**, never in the URL. A request contains an identifier or a name, never both:

=== "By identifier"

    ```json
    { "identifier_type": "dni", "identifier": "12345678Z", "life_cycle_status": ["VALID"] }
    ```

    `identifier_type` is a **search identifier** that your tenant's catalog declares for a type, for example `dni` or `colegiado`. The match is exact. EUDIStack does not store the value in clear text: it compares a hash of the value.

=== "By name"

    ```json
    { "subject": "garcia" }
    ```

    It searches the text in the holder name, and ignores case and accents. Minimum 3 characters.

The search accepts the same filters and the same pagination as the listing. It has a lower volume limit, because it searches personal data.

### New shape of the response

The listing and the search return `issuances` and `next_cursor`. The detail returns the same fields as the listing, and also `credential`:

```json
{
  "issuances": [
    {
      "id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
      "organization_identifier": "VATES-B12345678",
      "credential_configuration_id": "learcredential.employee.w3c.4",
      "credential_format": "jwt_vc_json",
      "life_cycle_status": "VALID",
      "subject": "María García López",
      "email": "maria.garcia@company.example",
      "delivery": "email",
      "valid_from": "2026-10-01T09:12:44Z",
      "valid_until": "2027-10-01T09:12:44Z",
      "created": "2026-10-01T09:10:02Z",
      "created_by": "hr-system@company.example",
      "updated": "2026-10-01T09:12:44Z"
    }
  ],
  "next_cursor": null
}
```

| Today | Next version |
|---|---|
| `credential_procedures[].credential_procedure` | `issuances[]` |
| `procedure_id` | `id` |
| `credential_type` (listing) | `credential_configuration_id` |
| `status` (listing), `lifeCycleStatus` (detail) | `life_cycle_status` |
| `created_at` | `created` |
| `expires_at` | `valid_until` |
| — | `next_cursor`, `credential_format`, `email`, `delivery`, `valid_from`, `created_by` |

`updated` becomes the date of creation or of the last status change.

---

## Full reference

The Query API contract, with its fields, responses and error codes, is in the [Issuer API reference](../api-reference/issuer.en.md#query-api).
