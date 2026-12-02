# M2M authentication

A system with no person present requests an `access_token` from **its tenant's Verifier**. Then it sends it on every call to the EUDIStack APIs, for example to the [Issuer](../issuer/index.en.md). It authenticates with its machine credential and its private key: `client_credentials` grant with `private_key_jwt` (RFC 7523).

There is no client registration. The machine credential is the identity of the system, and its powers decide what it can do.

[:material-file-document: **Verifier API reference**](../api-reference/verifier.en.md){ .md-button .md-button--primary }
[:material-key: Prepare access](../issuer/access.en.md){ .md-button }

??? tip "When to use this guide?"
    - A system of yours calls the EUDIStack APIs with no person present, for example to issue.
    - You already have your machine credential. If you do not, start with [Prepare access](../issuer/access.en.md).

??? info "Prerequisites"
    - Your machine credential (`learcredential.machine.w3c.3`), your P-256 private key and your `client_id`. See [Prepare access](../issuer/access.en.md).
    - Your tenant address, for example `https://sandbox.stg.eudistack.net`.

!!! abstract "In summary"
    1. **[Build the `client_assertion`](#how-to-build-the-client_assertion)**: a presentation of your credential, signed with your key.
    2. **[Request the token](#the-request)** from your tenant's Verifier with `client_credentials`.
    3. **Reuse the token** on every call for 15 minutes. Then request another one.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant S as Your system
    participant V as Verifier of your tenant
    participant A as EUDIStack API

    S->>S: Signs the presentation and the client_assertion with its key
    S->>V: POST /verifier/oidc/token (client_credentials)
    V->>V: Checks the credential, the signature and the tenant
    V-->>S: access_token (15 minutes)
    S->>A: Call with Bearer access_token
```

---

## Choose how to request the token

=== "Java SDK"

    The [Java SDK](#java-sdk) builds the request for you and checks at startup that the key and the credential match.

    ```java
    VerifierM2MClient client = VerifierM2MClient.builder()
        .verifierUrl("https://sandbox.stg.eudistack.net/verifier")
        .privateKey(privateKey)
        .credentialJwt(machineCredentialJwt)
        .build();

    AccessToken token = client.authenticate();
    ```

=== "Any language (HTTP)"

    Build two JWTs signed with your key and send one request. It is explained below, with an example script in Python.

---

## The request

```http
POST /verifier/oidc/token HTTP/1.1
Host: sandbox.stg.eudistack.net
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=did:key:zDnae...
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<JWT>
```

```json
{
  "access_token": "eyJraWQiOi...",
  "token_type": "Bearer",
  "expires_in": 899
}
```

The token lasts **15 minutes**. Reuse it on all calls until it expires, and request another one after that. Send it like this: `Authorization: Bearer <access_token>`.

### How to build the `client_assertion`

The `client_assertion` is a JWT that contains a presentation of your credential. Both are signed with your private key (ES256) and have your **public** key in the `jwk` header.

```mermaid
flowchart LR
    C["Machine credential<br/>(JWT)"] --> VP["Presentation (VP-JWT)<br/>vp.verifiableCredential = [credential]"]
    VP -->|Standard Base64| CA["client_assertion<br/>vp_token claim"]
    CA --> T["POST /verifier/oidc/token"]
```

**1. The presentation (VP-JWT)**

| Part | Value |
|---|---|
| Header | `{"alg": "ES256", "typ": "JWT", "jwk": <your public key in JWK>}` |
| `iss`, `sub` | Your `client_id` |
| `iat`, `exp` | Now and now + 5 minutes |
| `jti` | A new UUID |
| `vp` | `{"@context": ["https://www.w3.org/2018/credentials/v1"], "type": ["VerifiablePresentation"], "verifiableCredential": ["<your credential>"]}` |

**2. The `client_assertion`**

| Part | Value |
|---|---|
| Header | The same as the presentation header |
| `iss`, `sub` | Your `client_id` |
| `aud` | The address of your tenant's Verifier, exactly: `https://<tenant>.eudistack.net/verifier` |
| `iat`, `exp` | Now and now + 2 minutes |
| `jti` | A new UUID on each request. |
| `vp_token` | The presentation from point 1 encoded in **standard Base64** (with `=` padding), not in base64url |

### Example script (Python)

This script makes the full request. We tested it against the sandbox.

```python
# Usage: python get_token.py <tenant-address> <private-key.pem> <credential.jwt>
# Requires: pip install cryptography requests
import base64, json, sys, time, uuid

import requests
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives.asymmetric.utils import decode_dss_signature


def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()


def sign_es256(key, header: dict, payload: dict) -> str:
    signing_input = b64url(json.dumps(header).encode()) + "." + b64url(json.dumps(payload).encode())
    r, s = decode_dss_signature(key.sign(signing_input.encode(), ec.ECDSA(hashes.SHA256())))
    return signing_input + "." + b64url(r.to_bytes(32, "big") + s.to_bytes(32, "big"))


tenant_url, key_path, credential_path = sys.argv[1].rstrip("/"), sys.argv[2], sys.argv[3]
with open(key_path, "rb") as f:
    key = serialization.load_pem_private_key(f.read(), password=None)
with open(credential_path) as f:
    credential = f.read().strip()

numbers = key.public_key().public_numbers()
public_jwk = {"kty": "EC", "crv": "P-256",
              "x": b64url(numbers.x.to_bytes(32, "big")), "y": b64url(numbers.y.to_bytes(32, "big"))}

# The client_id is the did:key of the credential: credentialSubject.mandate.mandatee.id
claims = json.loads(base64.urlsafe_b64decode(credential.split(".")[1] + "=="))
vc = claims.get("vc", claims)
client_id = vc["credentialSubject"]["mandate"]["mandatee"]["id"]

verifier = tenant_url + "/verifier"
now = int(time.time())
header = {"alg": "ES256", "typ": "JWT", "jwk": public_jwk}

# 1. Presentation (VP) signed with your key, with the credential inside
vp_jwt = sign_es256(key, header, {
    "iss": client_id, "sub": client_id, "iat": now, "exp": now + 300, "jti": str(uuid.uuid4()),
    "vp": {"@context": ["https://www.w3.org/2018/credentials/v1"],
           "type": ["VerifiablePresentation"], "verifiableCredential": [credential]},
})

# 2. client_assertion (RFC 7523) that carries the presentation in vp_token, in standard Base64
client_assertion = sign_es256(key, header, {
    "iss": client_id, "sub": client_id, "aud": verifier, "iat": now, "exp": now + 120,
    "jti": str(uuid.uuid4()), "vp_token": base64.b64encode(vp_jwt.encode()).decode(),
})

# 3. Token request
response = requests.post(verifier + "/oidc/token", data={
    "grant_type": "client_credentials",
    "client_id": client_id,
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": client_assertion,
}, timeout=30)
print(response.status_code, file=sys.stderr)
print(response.text)
```

```bash
python get_token.py https://sandbox.stg.eudistack.net private-key.pem credential.jwt
```

---

## The tenant

The Verifier derives the tenant from the address you call: `sandbox` in `sandbox.stg.eudistack.net`. Then it compares it with the domain of your credential's power. If they do not match, you get no token. Always call the Verifier and the APIs of **your** tenant, and do not send a tenant header.

---

## Java SDK

[:material-language-java: **`eudistack-verifier-client-java`** on Maven Central](https://central.sonatype.com/artifact/net.eudistack/eudistack-verifier-client-java){ .md-button }
[:material-github: Source code](https://github.com/in2workspace/eudistack-verifier-client-java){ .md-button }

The SDK makes the same request as the script above. It does not depend on Spring or on a reactive stack. It needs Java 21 or later.

=== "Gradle"

    ```groovy
    dependencies {
        implementation 'net.eudistack:eudistack-verifier-client-java:0.2.0'
    }
    ```

=== "Maven"

    ```xml
    <dependency>
        <groupId>net.eudistack</groupId>
        <artifactId>eudistack-verifier-client-java</artifactId>
        <version>0.2.0</version>
    </dependency>
    ```

You configure three values: the Verifier address, your private key and your machine credential. The SDK takes the `client_id` from the credential.

```java
VerifierM2MClient client = VerifierM2MClient.builder()
    .verifierUrl("https://sandbox.stg.eudistack.net/verifier")
    .privateKey(privateKey)              // JWK JSON or hexadecimal scalar
    .credentialJwt(machineCredentialJwt)
    .build();

AccessToken token = client.authenticate();
```

`build()` checks that your private key matches the key of the credential (`cnf`). If it does not match, it fails at startup, not on the first request.

| Exception | When |
|---|---|
| `InvalidConfigurationException` | A value is missing, the key or the credential is not valid, or the address is not `https`. |
| `CredentialKeyMismatchException` | The private key does not match the credential. |
| `TokenRequestFailedException` | The Verifier rejects the request or does not respond. It gives `httpStatus()` and `responseBody()`. |

The configuration from a file (`.yaml` or `.properties`) is in the [SDK README](https://github.com/in2workspace/eudistack-verifier-client-java#readme).

---

## Errors

| HTTP | `error` | Cause | What to do |
|---|---|---|---|
| 400 | `invalid_client` | The tenant of the address is not the tenant of your credential. | Use your tenant address. |
| 400 | `invalid_client` | The credential is `learcredential.machine.sd.1`. | Request the W3C version, `learcredential.machine.w3c.3`. |
| 400 | `invalid_client` | `aud` is not exactly the Verifier address, or the JWT has expired. | Check the `client_assertion` claims and your system clock. |
| 400 | `invalid_client` | The signature is not from the key in the `jwk` header, or `vp_token` is in base64url. | Sign with your private key and encode `vp_token` in standard Base64. |
| 401 | | The API rejects the `access_token` because it has expired (15 minutes). | Request another token. |

??? warning "Security considerations"
    - Always call over `https`. The `client_assertion` is valid for a few minutes: anyone who captures it could use it during that time.
    - Do not write the `access_token`, the `client_assertion` or the private key to your logs.

---

## Next steps

- Make your first issuance with the token: [Quickstart](../issuer/quickstart.en.md).
- See the `token_endpoint` and its grants in the [Verifier API reference](../api-reference/verifier.en.md).
