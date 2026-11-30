# Autenticación M2M

Tu sistema pide un `access_token` al **Verifier de tu tenant** y lo envía en cada llamada al Emisor. Se autentica con su credencial de máquina y su clave privada: grant `client_credentials` con `private_key_jwt` (RFC 7523). No hay registro previo de cliente.

??? info "Requisitos previos"
    - Tu credencial de máquina (`learcredential.machine.w3c.3`), tu clave privada P-256 y tu `client_id`. Ver [Preparar el acceso](access.md).
    - La dirección de tu tenant, por ejemplo `https://sandbox.stg.eudistack.net`.

---

## Elige cómo

=== "SDK Java"

    El [SDK Java](../guides/verifier-m2m-sdk-java.md) construye la petición por ti y comprueba al arrancar que la clave y la credencial casan.

    ```java
    VerifierM2MClient client = VerifierM2MClient.builder()
        .verifierUrl("https://sandbox.stg.eudistack.net/verifier")
        .privateKey(privateKey)
        .credentialJwt(machineCredentialJwt)
        .build();

    AccessToken token = client.authenticate();
    ```

=== "Cualquier lenguaje (HTTP)"

    Construye dos JWT firmados con tu clave y envía una petición. Está explicado abajo, con un script de ejemplo en Python.

---

## La petición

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

El token dura **15 minutos**. Reutilízalo en todas las llamadas hasta que caduque y pide otro después. Envíalo así: `Authorization: Bearer <access_token>`.

### Cómo se construye el `client_assertion`

El `client_assertion` es un JWT que lleva dentro una presentación de tu credencial. Los dos se firman con tu clave privada (ES256) y llevan tu clave **pública** en la cabecera `jwk`.

```mermaid
flowchart LR
    C["Credencial de máquina<br/>(JWT)"] --> VP["Presentación (VP-JWT)<br/>vp.verifiableCredential = [credencial]"]
    VP -->|Base64 estándar| CA["client_assertion<br/>claim vp_token"]
    CA --> T["POST /verifier/oidc/token"]
```

**1. La presentación (VP-JWT)**

| Parte | Valor |
|---|---|
| Cabecera | `{"alg": "ES256", "typ": "JWT", "jwk": <tu clave pública en JWK>}` |
| `iss`, `sub` | Tu `client_id` |
| `iat`, `exp` | Ahora y ahora + 5 minutos |
| `jti` | Un UUID nuevo |
| `vp` | `{"@context": ["https://www.w3.org/2018/credentials/v1"], "type": ["VerifiablePresentation"], "verifiableCredential": ["<tu credencial>"]}` |

**2. El `client_assertion`**

| Parte | Valor |
|---|---|
| Cabecera | La misma que la de la presentación |
| `iss`, `sub` | Tu `client_id` |
| `aud` | La dirección del Verifier de tu tenant, exactamente: `https://<tenant>.<entorno>.eudistack.net/verifier` |
| `iat`, `exp` | Ahora y ahora + 2 minutos |
| `jti` | Un UUID nuevo en cada petición. |
| `vp_token` | La presentación del punto 1 codificada en **Base64 estándar** (con relleno `=`), no en base64url |

### Script de ejemplo (Python)

Este script hace la petición completa. Lo hemos probado contra el sandbox.

```python
# Uso: python get_token.py <direccion-del-tenant> <clave-privada.pem> <credencial.jwt>
# Requiere: pip install cryptography requests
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

# El client_id es el did:key de la credencial: credentialSubject.mandate.mandatee.id
claims = json.loads(base64.urlsafe_b64decode(credential.split(".")[1] + "=="))
vc = claims.get("vc", claims)
client_id = vc["credentialSubject"]["mandate"]["mandatee"]["id"]

verifier = tenant_url + "/verifier"
now = int(time.time())
header = {"alg": "ES256", "typ": "JWT", "jwk": public_jwk}

# 1. Presentación (VP) firmada con tu clave, con la credencial dentro
vp_jwt = sign_es256(key, header, {
    "iss": client_id, "sub": client_id, "iat": now, "exp": now + 300, "jti": str(uuid.uuid4()),
    "vp": {"@context": ["https://www.w3.org/2018/credentials/v1"],
           "type": ["VerifiablePresentation"], "verifiableCredential": [credential]},
})

# 2. client_assertion (RFC 7523) que lleva la presentación en vp_token, en Base64 estándar
client_assertion = sign_es256(key, header, {
    "iss": client_id, "sub": client_id, "aud": verifier, "iat": now, "exp": now + 120,
    "jti": str(uuid.uuid4()), "vp_token": base64.b64encode(vp_jwt.encode()).decode(),
})

# 3. Petición del token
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
python get_token.py https://sandbox.stg.eudistack.net clave-privada.pem credencial.jwt
```

---

## El tenant

El Verifier deduce el tenant de la dirección a la que llamas (`sandbox` en `sandbox.stg.eudistack.net`) y lo compara con el dominio del poder de tu credencial. Si no coinciden, no hay token. Llama siempre al Verifier y al Emisor de **tu** tenant, y no envíes cabecera de tenant.

---

## Errores frecuentes

| Respuesta | Causa probable | Qué hacer |
|---|---|---|
| `400 invalid_client` | El tenant de la dirección no es el de tu credencial. | Usa la dirección de tu tenant. |
| `400 invalid_client` | La credencial es `learcredential.machine.sd.1`. | Pide la versión W3C, `learcredential.machine.w3c.3`. |
| `400 invalid_client` | `aud` no es exactamente la dirección del Verifier, o el JWT ha caducado. | Revisa los claims del `client_assertion` y la hora de tu sistema. |
| `400 invalid_client` | La firma no es de la clave de la cabecera `jwk`, o `vp_token` va en base64url. | Firma con tu clave privada y codifica `vp_token` en Base64 estándar. |
| `401` del Emisor tras un rato | El `access_token` ha caducado (15 minutos). | Pide otro token. |

??? warning "Consideraciones de seguridad"
    - Llama siempre por `https`. El `client_assertion` vale durante unos minutos: quien lo capture podría usarlo en ese tiempo.
    - No registres en tus logs el `access_token`, el `client_assertion` ni la clave privada.

---

## Siguiente paso

Con el token, [haz tu primera emisión](quickstart.md).
