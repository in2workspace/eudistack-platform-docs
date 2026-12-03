# Query

Query from your backend what your organization has issued, without going through the Administration Portal. The API has three operations: the listing, the search by the person and the detail of an issuance.

[:material-file-document: **Query OpenAPI contract**](../api-reference/issuer.en.md#query-api){ .md-button .md-button--primary }
[:material-cog-transfer: Issue and deliver](issuance-api.en.md){ .md-button }

??? tip "When to use this guide?"
    - You need to know the status of an attestation you issued, for example before revoking it.
    - You need to find the attestations of a person.
    - You want to feed your own systems with what was issued.

??? info "Prerequisites"
    - An `access_token` from the Verifier, obtained with your machine credential. See [M2M authentication](../issuer/authentication.en.md).
    - The `Onboarding · Execute` power of your tenant. With the organization power you see the processes of your organization; with the tenant power, those of the whole tenant. See [the power of your credential](../issuer/access.en.md#the-power-of-your-credential).

!!! abstract "In summary"
    1. **[List what was issued](#list-what-was-issued)** by pages, with filters by status and by type.
    2. **[Search by the person](#search-by-the-person)** with their name or an identifier, in the request body.
    3. **[Request the detail](#issuance-detail)** only when you need the data of the attestation.

---

## List what was issued

`GET /issuer/api/v1/issuances`

Returns the issuance processes in your scope in pages, from the most recent change to the oldest. A change is the creation of the process or a change of status. The listing does not include the attestation data: to see it, request the [detail](#issuance-detail).

```http
GET /issuer/api/v1/issuances?life_cycle_status=VALID,REVOKED&credential_configuration_id=learcredential.employee.w3c.4&limit=50 HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

| Parameter | Description |
|---|---|
| `life_cycle_status` | One or more [statuses](#issuance-process-statuses), comma-separated. Without it, you get all statuses. |
| `credential_configuration_id` | Only one attestation type. |
| `limit` | Results per page, from 1 to 200. Default: 50. |
| `cursor` | Value of `next_cursor` from the previous page. |

You can combine the filters. The API ignores the parameters it does not know.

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
      "created_by": "anonymous",
      "updated": "2026-10-01T09:12:44Z"
    }
  ],
  "next_cursor": "eyJ0IjoiMjAyNi0xMC0wMVQwOToxMjo0NFoi..."
}
```

| Field | Description |
|---|---|
| `id` | Issuance process identifier. It is the same one the issuance returns in `Location`. |
| `organization_identifier` | Organization the process belongs to. |
| `credential_configuration_id` | Attestation type. |
| `credential_format` | Attestation format, for example `jwt_vc_json` or `dc+sd-jwt`. |
| `life_cycle_status` | Process status. See [Statuses](#issuance-process-statuses). |
| `subject` | Holder, machine or real-world object the attestation refers to. |
| `email` | Email of the holder, or of the person responsible for a machine attestation. |
| `delivery` | Delivery mode: `email`, `ui` or `direct`. |
| `valid_from`, `valid_until` | Start and end of the attestation validity. |
| `created` | Creation date of the process. |
| `created_by` | Who requested the issuance. Today it is almost always `anonymous`: do not use it to identify who issued. |
| `updated` | Date of the last change: the creation or the last change of status. |

### Go through all the pages

1. Request the first page without `cursor`.
2. If `next_cursor` is not `null`, request the next page with `cursor` set to that value.
3. Repeat step 2 until `next_cursor` is `null`.

Send the same filters on all pages. If you change a filter with a cursor, the API responds 400 `invalid_request`. The cursor is opaque: do not build or change it.

---

## Search by the person

`POST /issuer/api/v1/issuances/search`

Searches the processes of a person. The person's data goes in the **body**, never in the URL. A request carries a name or an identifier, never both.

=== "By name"

    ```json
    { "subject": "garcia", "life_cycle_status": ["VALID"] }
    ```

    Searches the text inside `subject`, ignoring case and accents. The text must have at least 3 characters, not counting spaces.

=== "By identifier"

    ```json
    { "identifier_type": "dni", "identifier": "12345678Z", "life_cycle_status": ["VALID"] }
    ```

    `identifier_type` is a **search identifier** that your tenant catalog declares for a type, for example `dni` or `colegiado`. Its values are not fixed: each tenant chooses its own. To find the ones of yours, see [Which identifiers your tenant has](#which-identifiers-your-tenant-has). The match is exact. EUDIStack does not store the value in clear: it compares a fingerprint of the value. If no type of your tenant declares that identifier, the API responds 400 `unknown_identifier_type`.

The search accepts the same filters and the same pagination as the listing, as body fields. `life_cycle_status` is a list. The response has the same shape as the listing. The API rejects the fields it does not know.

The search has a lower volume limit than the listing, because it searches personal data. See [Errors](#errors).

### Which identifiers your tenant has

The search identifiers are in the catalog of your tenant, in `search_identifiers` of each type. Read it with the same token you use to search:

```http
GET /issuer/api/v1/attestation-catalog HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

```json
[
  {
    "credential_configuration_id": "learcredential.employee.w3c.4",
    "enabled": true,
    "search_identifiers": [
      { "name": "organization_identifier", "field": ["credentialSubject", "mandate", "mandator", "organizationIdentifier"] }
    ],
    "...": "the rest of the configuration of the type"
  }
]
```

- `name` is the value you send in `identifier_type`.
- `field` is the attestation attribute that is compared with `identifier`.
- The `name` is a label of the catalog, not a field of the response. In the example, `organization_identifier` searches by the organization of the mandator of the credential. It is not the `organization_identifier` field of the listing, which is the organization the process belongs to.
- A type without identifiers has an empty `search_identifiers`: you can only search it by name.
- Each identifier applies only to its type. To search attestations of several types, each type must declare an identifier with the same `name`.

The identifiers are configured by the administrator of the tenant. If you need to search by an attribute that does not appear, ask your EUDIStack contact. When an identifier is added, EUDIStack also calculates it for what was already issued, within a few minutes. The full contract is in the [catalog API reference](../api-reference/issuer.en.md#catalog-api).

---

## Issuance detail

`GET /issuer/api/v1/issuances/{id}`

`{id}` is the issuance process identifier: the one the issuance returns in the `Location` header, or the `id` from the listing.

```http
GET /issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90 HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

The detail returns the same fields as the listing, plus `credential`: the attestation data.

```json
{
  "id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
  "credential_configuration_id": "learcredential.employee.w3c.4",
  "life_cycle_status": "VALID",
  "...": "the other fields of the listing",
  "credential": { "...": "attestation data" }
}
```

Each access to the detail is recorded, because it returns personal data. Request it only when you need the attestation data.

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

## Errors

Errors are returned as `application/problem+json` (RFC 9457). Base your logic on `type`, not on `title` or `detail`. In 400 errors, `violations` names each wrong field.

| HTTP | `type` | Cause | What to do |
|---|---|---|---|
| 400 | `invalid_request` | A parameter or a field is not valid. For example: `limit` outside 1 to 200, an unknown status, a cursor that is not valid or belongs to other filters, an `{id}` that is not a UUID, or a search with no criterion or with both. | Correct what `violations` shows. |
| 400 | `unknown_identifier_type` | No type of your tenant declares that search identifier. | Use an identifier of your tenant catalog, or search by name. |
| 401 | `invalid_token`, `authentication_error` | The token is missing, not valid or expired. | Request a new token. |
| 403 | `insufficient_permission` | The powers of your credential do not allow queries. | Check the powers of the machine credential. |
| 404 | `issuance_not_found` | The process does not exist or is outside your scope. | Check the identifier. |
| 429 | `rate_limited` | The volume limit was exceeded. For systems: 300 requests per minute and organization for the listing and the detail, 60 for the search. | Wait for the time in `Retry-After`. |
| 500 | `internal_error` | Internal error. | Retry later. |

??? warning "Security considerations"
    - The detail returns personal data of the holder. Request it only when you need it and do not keep it longer than necessary.
    - Do not put personal data in the URL, such as a national ID or an email: it stays in the logs of servers and intermediate proxies. To search by the person, use `POST /search`.

---

## Next steps

- Revoke an attestation with the process identifier: [Revoke](revocation-api.en.md).
- See all the fields, responses and error codes in the [Query API contract](../api-reference/issuer.en.md#query-api).
