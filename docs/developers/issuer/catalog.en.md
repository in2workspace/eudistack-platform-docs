# Type catalog

Each tenant has a **catalog** with the attestation types it can issue. When you issue, you give the type in `credential_configuration_id` and its data in `payload`. This page describes the generic EUDIStack types, as they are in the `sandbox` tenant.

## Which types your tenant has

The Issuer publishes the types enabled in your tenant in its metadata. No authentication is necessary:

```bash
curl -s https://sandbox.stg.eudistack.net/.well-known/openid-credential-issuer/issuer \
  | jq '.credential_configurations_supported | keys'
```

If you need a type that does not appear, ask your EUDIStack contact. If the type is not enabled, the API responds `400 unsupported_credential_type`.

## Summary

Your tenant's catalog can limit the delivery modes of a type. If the mode is not accepted, the API responds `409 delivery_mode_not_eligible`.

| `credential_configuration_id` | What it is | Format | Delivery modes | Default validity |
|---|---|---|---|---|
| `learcredential.employee.w3c.4` | Employee of an organization and their powers | `jwt_vc_json` | `email`, `ui` | 365 days |
| `learcredential.employee.sd.1` | The same, in SD-JWT VC | `dc+sd-jwt` | `email`, `ui` | 365 days |
| `learcredential.machine.w3c.3` | System or service of an organization and its powers | `jwt_vc_json` | `email`, `ui`, `direct` | 365 days |
| `learcredential.machine.sd.1` | The same, in SD-JWT VC | `dc+sd-jwt` | `email`, `ui`, `direct` | 365 days |
| `gx.labelcredential.w3c.2` | Compliance certification of a product (Gaia-X) | `jwt_vc_json` | `email`, `ui`, `direct` | 365 days |

- **Employee**: the attestation is bound to the key of the holder's wallet, which proves that it controls the key when it collects the attestation. For this reason it does not accept `direct`.
- **Machine**: it is bound to the public key that you send in `holder_key`. `holder_key` is **required in all three modes**, because a machine has no wallet to provide its key.
- **Product certification**: it is not bound to any key. To issue it, your credential needs the `Certification · Attest` power in your tenant's domain. Without it, the response is `403 insufficient_permission`.

Validity starts at issuance and lasts the default days of the type. EUDIStack applies the `validFrom` and `validUntil` dates of the `payload` only if your tenant's catalog allows you to set them for that type. If it does not allow it, EUDIStack ignores them.

---

## Employee attestation

`learcredential.employee.w3c.4` and `learcredential.employee.sd.1` have the same `payload`:

| Field | Required | Description |
|---|---|---|
| `mandator` | Yes | The organization that gives the powers. |
| `mandator.organizationIdentifier` | Yes | Tax ID with the country prefix, for example `VATES-B12345678`. |
| `mandator.organization`, `commonName`, `country`, `email`, `serialNumber` | No | Legal name, name, two-letter country, email and identification number. |
| `mandatee` | Yes | The person who receives the powers. |
| `mandatee.firstName`, `lastName`, `email` | No | First name, last name and email of the employee. |
| `mandatee.employeeId` | No | Internal identifier of the employee. |
| `power` | Yes | List of powers: each one with `type`, `domain`, `function` and `action`. |

```json
{
  "credential_configuration_id": "learcredential.employee.w3c.4",
  "delivery": "email",
  "email": "ana.garcia@company.example",
  "payload": {
    "mandator": {
      "organizationIdentifier": "VATES-B12345678",
      "organization": "Example Company, S.A.",
      "commonName": "Example Company, S.A.",
      "country": "ES",
      "email": "contact@company.example",
      "serialNumber": "B12345678"
    },
    "mandatee": {
      "firstName": "Ana",
      "lastName": "García",
      "email": "ana.garcia@company.example"
    },
    "power": [
      { "type": "domain", "domain": "sandbox", "function": "ProductOffering", "action": ["Create", "Update"] }
    ]
  }
}
```

Your system cannot grant some powers. With the organization power (`type: domain`, see [the power of your credential](access.en.md#the-power-of-your-credential)) you cannot grant `Onboarding · Execute` or `Certification · Attest`. With the tenant power (`type: organization`) you can grant both with `type: domain`, but not `Onboarding · Execute` with `type: organization`.

---

## Machine attestation

`learcredential.machine.w3c.3` and `learcredential.machine.sd.1`:

| Field | Required | Description |
|---|---|---|
| `holder_key` (outside `payload`) | Yes, in all modes | P-256 public key of the machine in JWK: `kty`, `crv`, `x` and `y`, without `d`. |
| `mandator` | Yes | The organization. `organizationIdentifier` is required. Same fields as for the employee. |
| `mandatee` | Yes | The machine. |
| `mandatee.domain` | Yes | Domain of the system, for example `https://hr.company.example`. |
| `mandatee.ipAddress` | No | IP address of the system. |
| `mandatee.serviceId` | No | Internal identifier of the service. Only in `learcredential.machine.sd.1`. |
| `power` | Yes | List of powers. |

```json
{
  "credential_configuration_id": "learcredential.machine.w3c.3",
  "delivery": "direct",
  "email": "owner@company.example",
  "holder_key": { "kty": "EC", "crv": "P-256", "x": "nwXuj7lneoJIyc_Te5sETJRjzkVMxeBHu8YfTvC5ae4", "y": "ecSmRm98lH2ha6ooaaIPqf9Oyn8e8IWcnRMZp9XLC4E" },
  "payload": {
    "mandator": {
      "organizationIdentifier": "VATES-B12345678",
      "organization": "Example Company, S.A.",
      "country": "ES"
    },
    "mandatee": { "domain": "https://billing.company.example" },
    "power": [
      { "type": "domain", "domain": "sandbox", "function": "ProductOffering", "action": ["Create"] }
    ]
  }
}
```

In `email`, the address is the address of the person responsible for the machine. EUDIStack fills in `mandatee.id` with the `did:key` of `holder_key`.

---

## Product certification

`gx.labelcredential.w3c.2`. The `payload` has the subject in `credentialSubject`:

| Field | Required | Description |
|---|---|---|
| `credentialSubject.id` | Yes | Identifier of the certified product, for example a `urn:uuid:`. |
| `credentialSubject.gx:labelLevel` | Yes | Label level: `BL`, `P` or `P+`. |
| `credentialSubject.gx:engineVersion` | Yes | Version of the compliance engine. |
| `credentialSubject.gx:rulesVersion` | Yes | Version of the rules. |
| `credentialSubject.gx:compliantCredentials` | Yes | List of evaluated attestations: `id`, `type` and `gx:digestSRI` of each one. |
| `credentialSubject.gx:validatedCriteria` | Yes | List of met criteria (URI). |

```json
{
  "credential_configuration_id": "gx.labelcredential.w3c.2",
  "delivery": "direct",
  "email": "certification@company.example",
  "payload": {
    "credentialSubject": {
      "id": "urn:uuid:3b8f3a5e-2c6d-4f1a-9a7e-1d2c3b4a5f60",
      "gx:labelLevel": "BL",
      "gx:engineVersion": "1.0.0",
      "gx:rulesVersion": "1.0.0",
      "gx:compliantCredentials": [
        { "id": "urn:uuid:8f1e2d3c-4b5a-4c6d-8e7f-9a0b1c2d3e4f", "type": "gx:LegalPerson", "gx:digestSRI": "sha256-..." }
      ],
      "gx:validatedCriteria": ["https://w3id.org/gaia-x/criteria#P1.1.1"]
    }
  }
}
```

---

## Search identifiers

A type can declare **search identifiers**: attributes of the attestation by which its issuances are searched with the [Query API](../guides/query-api.en.md#search-by-the-person), for example the holder's national ID or the tax ID of the organization that grants the powers.

- Each identifier has a `name`, which is the value of `identifier_type` in the search, and a `field`, the path of the attribute in the attestation.
- The names are chosen by the administrator of the tenant: lowercase letters, digits and `_`, up to 50 characters. Each tenant has its own.
- When an identifier is added, EUDIStack also calculates it for what was already issued of that type, within a few minutes.
- EUDIStack does not store the value in clear, only a fingerprint with a key of your own tenant.

To see the identifiers of your tenant, see [Which identifiers your tenant has](../guides/query-api.en.md#which-identifiers-your-tenant-has). To add one, ask your EUDIStack contact.

---

## If the `payload` is not valid

If the `payload` does not match the schema of the type, the API responds `400 payload_validation_error`. `violations` says what is missing or what is extra:

```json
{
  "type": "payload_validation_error",
  "title": "Payload validation failed",
  "status": 400,
  "detail": "Payload validation failed for learcredential.employee.w3c.4",
  "violations": [
    { "field": "$", "message": "$: required property 'mandatee' not found" }
  ]
}
```

Do not wrap the fields in `mandate`: the Issuer does that for you. With `"payload": {"mandate": {...}}`, the response is this same error.
