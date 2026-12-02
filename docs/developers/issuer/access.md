# Preparar el acceso

Tu sistema se identifica ante EUDIStack con una **credencial de máquina** (`LEARCredentialMachine`). La emitimos nosotros con tu clave pública, y tu sistema la usa con su clave privada para pedir tokens. No hay usuario, contraseña ni secreto compartido.

Este proceso es el mismo en el sandbox y en producción. Solo cambian el tenant y el entorno.

[:material-key: **Autenticación M2M**](../verifier/m2m.md){ .md-button .md-button--primary }
[:material-rocket-launch: Inicio rápido](quickstart.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Vas a integrar un sistema con el Emisor o con otra API de EUDIStack.
    - Necesitas una credencial de máquina nueva, o renovar la que tienes.

??? info "Requisitos previos"
    - `openssl`, y Python 3 con `pip install cryptography`.
    - Un gestor de secretos o un almacén de claves (HSM o KMS) para la clave privada.

!!! abstract "En resumen"
    1. **[Genera tu par de claves](#paso-1-genera-tu-par-de-claves)** P-256.
    2. **[Envíanos tus datos](#paso-2-envianos-tus-datos)** con tu clave pública.
    3. **[Recibe tu credencial](#paso-3-recibe-tu-credencial)** de máquina y tu `client_id`.
    4. **[Guarda la clave y la credencial](#paso-4-guarda-la-clave-y-la-credencial)** en tu gestor de secretos.

---

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant S as Tu equipo
    participant E as EUDIStack

    S->>S: Genera un par de claves P-256
    S->>E: Clave pública + datos de la organización y del sistema
    E->>E: Emite tu credencial de máquina
    E-->>S: Credencial (JWT) + client_id + dirección del tenant
    S->>S: Guarda la clave privada y la credencial en su gestor de secretos
```

---

## Paso 1: Genera tu par de claves

Genera un par de claves de curva **P-256** (algoritmo ES256) en tu sistema. En producción, hazlo a ser posible en un almacén de claves (HSM o KMS).

```bash
openssl ecparam -name prime256v1 -genkey -noout -out clave-privada.pem
openssl ec -in clave-privada.pem -pubout -out clave-publica.pem
```

La clave pública se nos envía en formato **JWK** (RFC 7517), con exactamente estos cuatro campos. Este script la convierte desde el fichero PEM:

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
python jwk.py clave-publica.pem
```

```json
{"kty": "EC", "crv": "P-256", "x": "nwXuj7lneoJIyc_Te5sETJRjzkVMxeBHu8YfTvC5ae4", "y": "ecSmRm98lH2ha6ooaaIPqf9Oyn8e8IWcnRMZp9XLC4E"}
```

!!! danger "Nunca envíes la clave privada"
    La clave privada no sale de tu sistema. Un JWK con el campo `d` contiene la clave privada: si lo envías por error, genera un par nuevo.

---

## Paso 2: Envíanos tus datos

Envía estos datos a [support@eudistack.net](mailto:support@eudistack.net), o a tu interlocutor de EUDIStack si ya tienes uno:

| Dato | Ejemplo | Para qué |
|---|---|---|
| Identificador de tu organización: NIF con el prefijo de país | `VATES-B12345678` | Tu organización en la credencial |
| Denominación legal y país | `Empresa Ejemplo, S.A.`, `ES` | Tu organización en la credencial |
| Nombre, correo y número de certificado del representante que firma el alta | | Quién responde de la credencial |
| Dominio del sistema que se integra | `https://rrhh.empresa.example` | Identifica a tu sistema en los tokens |
| Clave pública en JWK | Ver el paso 1 | Ata la credencial a tu clave |
| Qué vas a hacer: tipos de atestación que emitirás y modos de entrega | `learcredential.employee.w3c.4` por `email` | Habilitar los tipos en tu tenant |
| Para quién emitirá tu sistema: solo para tu organización, o para las organizaciones de tu tenant | Solo para la nuestra | Elegir el poder de la credencial (ver el paso 3) |

---

## Paso 3: Recibe tu credencial

Te devolvemos:

| Qué | Descripción |
|---|---|
| **Credencial de máquina** | Un JWT firmado por EUDIStack, de tipo `learcredential.machine.w3c.3`. No contiene nada secreto: solo es útil con tu clave privada. Vigencia por defecto: un año. |
| **`client_id`** | El identificador de tu sistema en los tokens, de la forma `did:key:zDnae…`. Se deriva de tu clave pública y está también dentro de la credencial, en `credentialSubject.mandate.mandatee.id`. |
| **Dirección de tu tenant** | Por ejemplo `https://sandbox.stg.eudistack.net` para el sandbox. |

### El poder de tu credencial

Lo que tu sistema puede hacer lo decide el poder `Onboarding · Execute` de su credencial. Hay dos variantes, que se distinguen por el campo `type` del poder:

| Tu sistema es… | Poder | Qué puede hacer |
|---|---|---|
| **El sistema de una organización** dentro de un tenant. Es el caso habitual. | `{"type": "domain", "domain": "<tenant>", "function": "Onboarding", "action": ["Execute"]}` | Emite, consulta y revoca las atestaciones **de su organización**. No ve lo que emiten las demás organizaciones del tenant. |
| **El sistema que gestiona el tenant** y emite para varias de sus organizaciones. | `{"type": "organization", "domain": "<tenant>", "function": "Onboarding", "action": ["Execute"]}` | Lo mismo en **todas las organizaciones del tenant**. Puede emitir para otra organización del tenant con el campo `organization` de la emisión, y conceder el poder de administrar una organización. |

`<tenant>` es el nombre de tu tenant, por ejemplo `sandbox`. En los dos casos, el poder solo vale en ese tenant: el Verifier no da token si llamas a la dirección de otro tenant.

Pide la segunda variante solo si tu sistema tiene que emitir en nombre de otras organizaciones. Da acceso a los datos de todo el tenant.

!!! warning "Usa la credencial W3C"
    Para pedir tokens, la credencial de máquina tiene que ser `learcredential.machine.w3c.3`. Con la versión SD-JWT (`learcredential.machine.sd.1`), el Verifier responde `400 invalid_client`.

---

## Paso 4: Guarda la clave y la credencial

- Guarda la **clave privada** en un gestor de secretos (por ejemplo AWS Secrets Manager, Azure Key Vault o HashiCorp Vault). Nunca en el código, en el repositorio ni en los registros.
- Guarda la **credencial** y el **`client_id`** junto a la configuración del sistema.
- Anota la fecha de caducidad de la credencial y pide una nueva antes de que caduque. El proceso es el mismo; puedes reutilizar la clave o generar otra.
- Si la clave privada se compromete, avísanos para revocar la credencial.

??? warning "Consideraciones de seguridad"
    - La clave privada es la identidad de tu sistema. No la envíes nunca, tampoco a EUDIStack.
    - Un JWK con el campo `d` contiene la clave privada. Envía solo `kty`, `crv`, `x` e `y`.
    - Si la clave privada se compromete, avísanos para revocar la credencial.

---

## Siguientes pasos

- Pide un token de acceso con tu credencial: [Autenticación M2M](../verifier/m2m.md).
- Haz tu primera emisión en el sandbox: [Inicio rápido](quickstart.md).
