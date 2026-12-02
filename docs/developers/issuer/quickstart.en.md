# Quickstart: your first issuance

In a few minutes you issue an attestation in the sandbox, open it in the web wallet and query its status. You use `curl` and the script from [M2M authentication](../verifier/m2m.en.md).

[:material-file-document: **Issuer API reference**](../api-reference/issuer.en.md){ .md-button .md-button--primary }
[:material-cog-transfer: Issue and deliver](../guides/issuance-api.en.md){ .md-button }

??? tip "When to use this guide?"
    - You want to see a full issuance before you code your integration.
    - You already have your machine credential for the `sandbox` tenant.

??? info "Prerequisites"
    - Your machine credential for the `sandbox` tenant, your private key and your `client_id`. See [Prepare access](access.en.md).
    - The `get_token.py` script from [M2M authentication](../verifier/m2m.en.md#example-script-python), with Python 3 and `pip install cryptography requests`.
    - `curl` and `jq`.

!!! abstract "In summary"
    1. **[Request a token](#step-1-request-a-token)** with your machine credential.
    2. **[Issue an attestation](#step-2-issue-an-attestation)** for an employee with `delivery: ui`.
    3. **[Open it in the wallet](#step-3-open-it-in-the-wallet)** and **[query its status](#step-4-query-its-status)**.
    4. **[Renew the offer](#step-5-renew-the-offer-if-it-expires)** or **[revoke the attestation](#step-6-revoke-the-attestation-optional)**, if you need to.

---

## Step 1: Request a token

```bash
export TENANT=https://sandbox.stg.eudistack.net
export TOKEN=$(python get_token.py $TENANT private-key.pem credential.jwt | jq -r .access_token)
```

The token lasts 15 minutes. If a call responds 401, repeat this step.

---

## Step 2: Issue an attestation

Issue an employee attestation (`learcredential.employee.w3c.4`) for yourself. With `delivery: ui`, the API returns the offer to you instead of sending it by email.

Replace the `mandator` with the data of your organization, as it is in your machine credential. Put your email in `email` and in `mandatee.email`.

```bash
curl -s -D headers.txt -X POST $TENANT/issuer/api/v1/issuances \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -d '{
    "credential_configuration_id": "learcredential.employee.w3c.4",
    "delivery": "ui",
    "grant_type": "urn:ietf:params:oauth:grant-type:pre-authorized_code",
    "email": "your-email@company.example",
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
        "lastName": "Test",
        "email": "your-email@company.example"
      },
      "power": [
        { "type": "domain", "domain": "sandbox", "function": "ProductOffering", "action": ["Create", "Update"] }
      ]
    }
  }' | tee response.json | jq
```

```json
{
  "responses": [
    {
      "channel": "ui",
      "status": 200,
      "body": {
        "credential_offer_uri": "openid-credential-offer://?credential_offer_uri=https%3A%2F%2Fsandbox.stg.eudistack.net%2Fissuer%2Foid4vci%2Fv1%2Fcredential-offer%2FVwwSFXMjQOa-s7OC5zPDSQ"
      }
    }
  ]
}
```

Store the process identifier, which comes in the `Location` header:

```bash
export ID=$(grep -i '^location:' headers.txt | tr -d '\r' | awk -F/ '{print $NF}')
echo $ID
```

---

## Step 3: Open it in the wallet

Convert the offer into a link to the sandbox web wallet and open it in the browser:

```bash
jq -r '.responses[0].body.credential_offer_uri' response.json \
  | sed "s|^openid-credential-offer://|$TENANT/wallet/protocol/callback|"
```

Log in to the wallet and accept the attestation. If the wallet asks you for a code, you receive it by email. The offer expires after 10 minutes: if it expires, go to step 5.

---

## Step 4: Query its status

```bash
curl -s $TENANT/issuer/api/v1/issuances/$ID -H "Authorization: Bearer $TOKEN" | jq '{id, life_cycle_status}'
```

```json
{
  "id": "fc3518e4-0661-4170-b48c-915ea3204cd4",
  "life_cycle_status": "DRAFT"
}
```

While you do not collect it, the status is `DRAFT`. When you accept it in the wallet, it changes to `VALID`.

---

## Step 5: Renew the offer if it expires

```bash
curl -s -X POST $TENANT/issuer/api/v1/issuances/$ID/credential-offer -H "Authorization: Bearer $TOKEN" | jq
```

The response has a new `credential_offer_uri`. Repeat step 3 with it.

---

## Step 6: Revoke the attestation (optional)

When the attestation is `VALID`, you can revoke it. This is irreversible:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST $TENANT/issuer/api/v1/issuances/$ID/revocation \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"reason": "Quickstart test"}'
```

The response is `204`, with no body. The process changes to `REVOKED`.

??? warning "Security considerations"
    - The token gives access to the APIs of your tenant for 15 minutes. Do not paste it in tickets or chats.
    - Use only test data in the sandbox.

---

## Next steps

- Choose the delivery mode for your case and handle retries and errors: [Issue and deliver](../guides/issuance-api.en.md).
- See what data each attestation type has: [Type catalog](catalog.en.md).
- Integrate query and revocation into your processes: [Query](../guides/query-api.en.md) and [Revoke](../guides/revocation-api.en.md).
