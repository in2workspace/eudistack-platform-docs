# Prepare access

Your system identifies itself to EUDIStack with a **machine credential** (`LEARCredentialMachine`). We issue it with your public key, and your system uses it with its private key to request tokens. There is no user, password or shared secret.

This process is the same in the sandbox and in production. Only the tenant and the environment change.

[:material-key: **M2M authentication**](../verifier/m2m.en.md){ .md-button .md-button--primary }
[:material-rocket-launch: Quickstart](quickstart.en.md){ .md-button }

??? tip "When to use this guide?"
    - You will integrate a system with the Issuer or with another EUDIStack API.
    - You need a new machine credential, or you need to renew the one you have.

??? info "Prerequisites"
    - `openssl`, and Python 3 with `pip install cryptography`.
    - A secrets manager or a key store (HSM or KMS) for the private key.

!!! abstract "In summary"
    1. **[Generate your key pair](#step-1-generate-your-key-pair)** on the P-256 curve.
    2. **[Send us your data](#step-2-send-us-your-data)** with your public key.
    3. **[Receive your credential](#step-3-receive-your-credential)** and your `client_id`.
    4. **[Store the key and the credential](#step-4-store-the-key-and-the-credential)** in your secrets manager.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant S as Your team
    participant E as EUDIStack

    S->>S: Generates a P-256 key pair
    S->>E: Public key + organization and system data
    E->>E: Issues your machine credential
    E-->>S: Credential (JWT) + client_id + tenant address
    S->>S: Stores the private key and the credential in its secrets manager
```

---

## Step 1: Generate your key pair

Generate a key pair on the **P-256** curve (ES256 algorithm) in your system. In production, do it in a key store (HSM or KMS) if possible.

```bash
openssl ecparam -name prime256v1 -genkey -noout -out private-key.pem
openssl ec -in private-key.pem -pubout -out public-key.pem
```

Send us the public key in **JWK** format (RFC 7517), with exactly these four fields. This script converts it from the PEM file:

```python
# pip install cryptography
import base64, json, sys
from cryptography.hazmat.primitives.serialization import load_pem_public_key

def b64url(n):
    return base64.urlsafe_b64encode(n.to_bytes(32, "big")).rstrip(b"=").decode()

with open(sys.argv[1], "rb") as f:
    numbers = load_pem_public_key(f.read()).public_numbers()
print(json.dumps({"kty": "EC", "crv": "P-256", "x": b64url(numbers.x), "y": b64url(numbers.y)}))
```

```bash
python jwk.py public-key.pem
```

```json
{"kty": "EC", "crv": "P-256", "x": "nwXuj7lneoJIyc_Te5sETJRjzkVMxeBHu8YfTvC5ae4", "y": "ecSmRm98lH2ha6ooaaIPqf9Oyn8e8IWcnRMZp9XLC4E"}
```

!!! danger "Never send the private key"
    The private key does not leave your system. A JWK with the `d` field contains the private key: if you send it by mistake, generate a new pair.

---

## Step 2: Send us your data

Send this data to [support@eudistack.net](mailto:support@eudistack.net), or to your EUDIStack contact if you already have one:

| Data | Example | What for |
|---|---|---|
| Identifier of your organization: tax ID with the country prefix | `VATES-B12345678` | Your organization in the credential |
| Legal name and country | `Example Company, S.A.`, `ES` | Your organization in the credential |
| Name, email and certificate number of the representative who signs the sign-up | | Who is responsible for the credential |
| Domain of the system that integrates | `https://hr.company.example` | Identifies your system in the tokens |
| Public key in JWK | See step 1 | Binds the credential to your key |
| What you will do: attestation types you will issue and delivery modes | `learcredential.employee.w3c.4` by `email` | Enable the types in your tenant |
| For whom your system will issue: only for your organization, or for the organizations of your tenant | Only for ours | Choose the power of the credential (see step 3) |

---

## Step 3: Receive your credential

We return to you:

| What | Description |
|---|---|
| **Machine credential** | A JWT signed by EUDIStack, of type `learcredential.machine.w3c.3`. It contains nothing secret: it is only useful with your private key. Default validity: one year. |
| **`client_id`** | The identifier of your system in the tokens, in the form `did:key:zDnae…`. It is derived from your public key and is also inside the credential, in `credentialSubject.mandate.mandatee.id`. |
| **Your tenant address** | For example `https://sandbox.stg.eudistack.net` for the sandbox. |

### The power of your credential

The `Onboarding · Execute` power of the credential decides what your system can do. There are two variants. The `type` field of the power tells them apart:

| Your system is… | Power | What it can do |
|---|---|---|
| **The system of one organization** inside a tenant. This is the usual case. | `{"type": "domain", "domain": "<tenant>", "function": "Onboarding", "action": ["Execute"]}` | It issues, queries and revokes the attestations **of its organization**. It does not see what the other organizations of the tenant issue. |
| **The system that manages the tenant** and issues for several of its organizations. | `{"type": "organization", "domain": "<tenant>", "function": "Onboarding", "action": ["Execute"]}` | The same in **all the organizations of the tenant**. It can issue for another organization of the tenant with the `organization` field of the issuance, and grant the power to administer an organization. |

`<tenant>` is the name of your tenant, for example `sandbox`. In both cases, the power is valid only in that tenant: the Verifier gives no token if you call the address of another tenant.

Ask for the second variant only if your system must issue on behalf of other organizations. It gives access to the data of the whole tenant.

!!! warning "Use the W3C credential"
    To request tokens, the machine credential must be `learcredential.machine.w3c.3`. With the SD-JWT version (`learcredential.machine.sd.1`), the Verifier responds `400 invalid_client`.

---

## Step 4: Store the key and the credential

- Store the **private key** in a secrets manager (for example AWS Secrets Manager, Azure Key Vault or HashiCorp Vault). Never in the code, the repository or the logs.
- Store the **credential** and the **`client_id`** with the system configuration.
- Write down the expiry date of the credential and request a new one before it expires. The process is the same; you can reuse the key or generate a new one.
- If the private key is compromised, tell us so that we revoke the credential.

??? warning "Security considerations"
    - The private key is the identity of your system. Never send it, not even to EUDIStack.
    - A JWK with the `d` field contains the private key. Send only `kty`, `crv`, `x` and `y`.
    - If the private key is compromised, tell us so that we revoke the credential.

---

## Next steps

- Request an access token with your credential: [M2M authentication](../verifier/m2m.en.md).
- Make your first issuance in the sandbox: [Quickstart](quickstart.en.md).
