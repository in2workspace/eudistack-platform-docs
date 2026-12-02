# Autenticación M2M

Un sistema sin persona presente pide un `access_token` al **Verifier de su tenant**. Después lo envía en cada llamada a las APIs de EUDIStack, por ejemplo al [Emisor](../issuer/index.md). Se autentica con su credencial de máquina y su clave privada: grant `client_credentials` con `private_key_jwt` (RFC 7523).

No hay alta como cliente. La credencial de máquina es la identidad del sistema, y sus poderes deciden qué puede hacer.

[:material-file-document: **Referencia de la API del Verificador**](../api-reference/verifier.md){ .md-button .md-button--primary }
[:material-key: Preparar el acceso](../issuer/access.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Un sistema tuyo llama a las APIs de EUDIStack sin persona presente, por ejemplo para emitir.
    - Ya tienes tu credencial de máquina. Si no la tienes, empieza por [Preparar el acceso](../issuer/access.md).

??? info "Requisitos previos"
    - Tu credencial de máquina (`learcredential.machine.w3c.3`), tu clave privada P-256 y tu `client_id`. Ver [Preparar el acceso](../issuer/access.md).
    - La dirección de tu tenant, por ejemplo `https://sandbox.stg.eudistack.net`.

!!! abstract "En resumen"
    1. **[Construye el `client_assertion`](#como-se-construye-el-client_assertion)**: una presentación de tu credencial, firmada con tu clave.
    2. **[Pide el token](#la-peticion)** al Verifier de tu tenant con `client_credentials`.
    3. **Reutiliza el token** en cada llamada durante 15 minutos. Después, pide otro.

---

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant S as Tu sistema
    participant V as Verifier de tu tenant
    participant A as API de EUDIStack

    S->>S: Firma la presentación y el client_assertion con su clave
    S->>V: POST /verifier/oidc/token (client_credentials)
    V->>V: Comprueba la credencial, la firma y el tenant
    V-->>S: access_token (15 minutos)
    S->>A: Llamada con Bearer access_token
```

---

## Elige cómo pedir el token

=== "SDK Java"

    El [SDK Java](#sdk-java) construye la petición por ti y comprueba al arrancar que la clave y la credencial casan.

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
| `aud` | La dirección del Verifier de tu tenant, exactamente: `https://<tenant>.eudistack.net/verifier` |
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

El Verifier deduce el tenant de la dirección a la que llamas: `sandbox` en `sandbox.stg.eudistack.net`. Después lo compara con el dominio del poder de tu credencial. Si no coinciden, no hay token. Llama siempre al Verifier y a las APIs de **tu** tenant, y no envíes cabecera de tenant.

---

## SDK Java

[:material-language-java: **`eudistack-verifier-client-java`** en Maven Central](https://central.sonatype.com/artifact/net.eudistack/eudistack-verifier-client-java){ .md-button }
[:material-github: Código fuente](https://github.com/in2workspace/eudistack-verifier-client-java){ .md-button }

El SDK hace la misma petición que el script de arriba. No depende de Spring ni de un stack reactivo. Necesita Java 21 o superior.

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

Configuras tres valores: la dirección del Verifier, tu clave privada y tu credencial de máquina. El SDK saca el `client_id` de la credencial.

```java
VerifierM2MClient client = VerifierM2MClient.builder()
    .verifierUrl("https://sandbox.stg.eudistack.net/verifier")
    .privateKey(privateKey)              // JWK JSON o escalar hexadecimal
    .credentialJwt(machineCredentialJwt)
    .build();

AccessToken token = client.authenticate();
```

`build()` comprueba que tu clave privada corresponde a la clave de la credencial (`cnf`). Si no corresponde, falla al arrancar, no en la primera petición.

| Excepción | Cuándo |
|---|---|
| `InvalidConfigurationException` | Falta un valor, la clave o la credencial no son válidas, o la dirección no es `https`. |
| `CredentialKeyMismatchException` | La clave privada no corresponde a la credencial. |
| `TokenRequestFailedException` | El Verifier rechaza la petición o no responde. Da `httpStatus()` y `responseBody()`. |

La configuración desde fichero (`.yaml` o `.properties`) está en el [README del SDK](https://github.com/in2workspace/eudistack-verifier-client-java#readme).

---

## Errores

| HTTP | `error` | Causa | Qué hacer |
|---|---|---|---|
| 400 | `invalid_client` | El tenant de la dirección no es el de tu credencial. | Usa la dirección de tu tenant. |
| 400 | `invalid_client` | La credencial es `learcredential.machine.sd.1`. | Pide la versión W3C, `learcredential.machine.w3c.3`. |
| 400 | `invalid_client` | `aud` no es exactamente la dirección del Verifier, o el JWT ha caducado. | Revisa los claims del `client_assertion` y la hora de tu sistema. |
| 400 | `invalid_client` | La firma no es de la clave de la cabecera `jwk`, o `vp_token` va en base64url. | Firma con tu clave privada y codifica `vp_token` en Base64 estándar. |
| 401 | | La API rechaza el `access_token` porque ha caducado (15 minutos). | Pide otro token. |

??? warning "Consideraciones de seguridad"
    - Llama siempre por `https`. El `client_assertion` vale durante unos minutos: quien lo capture podría usarlo en ese tiempo.
    - No registres en tus logs el `access_token`, el `client_assertion` ni la clave privada.

---

## Siguientes pasos

- Haz tu primera emisión con el token: [Inicio rápido](../issuer/quickstart.md).
- Consulta el `token_endpoint` y sus grants en la [referencia de la API del Verificador](../api-reference/verifier.md).
