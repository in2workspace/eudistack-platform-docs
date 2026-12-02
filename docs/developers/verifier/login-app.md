# Login en tu aplicación

Tu aplicación es cliente OpenID Connect del Verifier. Usa el Authorization Code Flow con PKCE, como con cualquier proveedor OIDC. Lo que cambia es la pantalla de login: el Verifier pide al usuario que presente su credencial con el wallet. Si el wallet está en otro dispositivo, el usuario escanea un QR. Si está en el mismo, pulsa un botón.

[:material-file-document: **Referencia de la API del Verificador**](../api-reference/verifier.md){ .md-button .md-button--primary }
[:material-account-multiple: SSO entre aplicaciones](../guides/sso-multi-app.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Tu aplicación sabe integrar un proveedor OIDC (Spring Security, Auth.js, oidc-client-ts, una librería certificada por la OpenID Foundation…).
    - Tu aplicación no usa un IdP propio. Si lo usa, sigue [Tu IdP como broker](idp-broker.md).

??? info "Requisitos previos"
    - Tu aplicación, **dada de alta como cliente** del tenant. Ver [el alta](index.md#el-alta-como-cliente).
    - Una **librería OIDC** con Authorization Code, PKCE `S256` y firmas `ES256`.
    - Con servidor: un **par de claves EC P-256** y una URL pública con tu clave pública en formato JWKS.

!!! abstract "En resumen"
    1. **[Lanza la autorización](#paso-1-lanza-la-autorizacion)** con PKCE `S256`, un `state` nuevo y un `nonce`.
    2. **[Canjea el código](#paso-2-canjea-el-codigo)** y valida el ID Token con las claves del discovery.
    3. **[Lee los atributos](#paso-3-lee-los-atributos)** y vincula el login con tu usuario.
    4. **[Mantén y cierra la sesión](#paso-4-manten-y-cierra-la-sesion)**.

---

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant App as Tu aplicación
    participant Browser as Navegador
    participant Verifier as Verifier de EUDIStack
    participant Wallet as Wallet

    App->>Browser: Redirige a /verifier/oidc/authorize (PKCE, state, nonce)
    Browser->>Verifier: Petición de autorización
    Verifier-->>Browser: Pantalla de login (QR o botón)
    Wallet->>Verifier: Presenta la credencial
    Verifier->>Verifier: Firma, emisor de confianza, caducidad y revocación
    Verifier-->>Browser: Vuelve a tu redirect_uri?code=…&state=…&iss=…
    App->>Verifier: POST /verifier/oidc/token (código + code_verifier)
    Verifier-->>App: id_token, access_token y refresh_token
```

El Verifier comprueba la credencial antes de emitir el código. Si la credencial está revocada, caducada o su emisor no es de confianza, el login no termina y tu aplicación no recibe ningún código.

---

## Tipos de cliente

| Tipo | Para quién | Autenticación en el canje | PKCE |
|---|---|---|---|
| **Confidencial** | Aplicaciones con servidor propio | `private_key_jwt`: un JWT firmado en `ES256` con tu clave privada (RFC 7523) | Obligatorio, `S256` |
| **Público** | Aplicaciones sin servidor: SPA o aplicación móvil | Ninguna (`none`) | Obligatorio, `S256` |

Si tienes servidor, elige el cliente confidencial. Los tokens quedan en tu servidor, y el canje necesita tu clave privada además del verificador PKCE.

---

## Paso 1: Lanza la autorización

Redirige el navegador al `authorization_endpoint` del discovery:

```http
GET /verifier/oidc/authorize?
  response_type=code&
  client_id=<tu-client-id>&
  redirect_uri=https%3A%2F%2Fportal.empresa.example%2Foidc%2Fcallback&
  scope=openid%20learcredential%20offline_access&
  state=4f1c2a9e-7b3d-4c8e-9a51-2d6f0e8b7c13&
  nonce=b8e2d1f4-3a6c-4e9b-8d70-1c5a9f2e6b48&
  code_challenge=i2oTsSGNMAWUkSB6JyeIQCXdDX5gPVEN_N3XmccjYNo&
  code_challenge_method=S256
```

| Parámetro | Valor |
|---|---|
| `response_type` | Siempre `code`. |
| `client_id` | El de tu alta. |
| `redirect_uri` | Una de las de tu alta, exactamente igual: esquema, host, puerto y ruta. |
| `scope` | `openid learcredential offline_access`. `learcredential` pide la LEARCredentialEmployee. `offline_access` pide el Refresh Token. Pide solo los scopes de tu alta. |
| `state` | Un valor aleatorio **nuevo en cada login**, de hasta 2048 caracteres. Guárdalo en la sesión del navegador y compruébalo a la vuelta. El Verifier rechaza un `state` que ya está en uso. |
| `nonce` | Un valor aleatorio nuevo en cada login. Vuelve en el ID Token: compruébalo. |
| `code_challenge`, `code_challenge_method` | PKCE: `BASE64URL(SHA-256(code_verifier))` y siempre `S256`. Obligatorio para todos los clientes. El Verifier rechaza `plain`. |

---

## Paso 2: Canjea el código

El navegador vuelve a tu `redirect_uri` con `code`, `state` e `iss`. Antes de canjear el código:

1. Comprueba que `state` es el que guardaste para este navegador.
2. Comprueba que `iss` es igual al `issuer` del discovery (RFC 9207).

Canjea el código en el `token_endpoint` cuanto antes: es de un solo uso.

=== "Cliente confidencial"

    ```http
    POST /verifier/oidc/token
    Content-Type: application/x-www-form-urlencoded

    grant_type=authorization_code&
    client_id=<tu-client-id>&
    code=e7e168e7-6a02-42d8-ad9f-0b5edb51ba6f&
    redirect_uri=https%3A%2F%2Fportal.empresa.example%2Foidc%2Fcallback&
    code_verifier=nCk4LYmjcikQMRfI7rNzci1wnC8sn6kuVfDxj5qvF6k&
    client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer&
    client_assertion=eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6InBvcnRhbC0yMDI2In0…
    ```

    El `client_assertion` es un JWT firmado con tu clave privada en `ES256`. Su cabecera lleva el `kid` de tu JWKS:

    ```json
    {
      "iss": "<tu-client-id>",
      "sub": "<tu-client-id>",
      "aud": "https://<tenant>.eudistack.net/verifier",
      "jti": "0b9d3c2e-5f61-4a8b-9e47-1d2c3b4a5f60",
      "iat": 1794304160,
      "exp": 1794304280
    }
    ```

    `aud` es el `issuer` del discovery. El Verifier también acepta el `token_endpoint`. Usa un `jti` nuevo y una caducidad corta en cada canje.

=== "Cliente público"

    ```http
    POST /verifier/oidc/token
    Content-Type: application/x-www-form-urlencoded

    grant_type=authorization_code&
    client_id=<tu-client-id>&
    code=e7e168e7-6a02-42d8-ad9f-0b5edb51ba6f&
    redirect_uri=https%3A%2F%2Fportal.empresa.example%2Foidc%2Fcallback&
    code_verifier=nCk4LYmjcikQMRfI7rNzci1wnC8sn6kuVfDxj5qvF6k
    ```

La respuesta lleva los tres tokens:

```json
{
  "access_token": "eyJraWQiOiJkaWQ6a2V5Ono…",
  "id_token": "eyJraWQiOiJkaWQ6a2V5Ono…",
  "refresh_token": "FvqdvpiHzeroCq4f6VVdFJ1CvfMxDdWqpMx-3k0e4PI",
  "token_type": "Bearer",
  "expires_in": 899
}
```

**Valida el ID Token** antes de usarlo (OpenID Connect Core §3.1.3.7):

- La firma, con la clave del `jwks_uri` cuyo `kid` coincide con el de la cabecera. El Verifier firma en **`ES256`** (EC P-256). Si el `kid` no está entre tus claves guardadas, descarga el `jwks_uri` una vez más, como mucho una vez por minuto. Si sigue sin estar, rechaza el token.
- `iss` igual al `issuer` del discovery, `aud` igual a tu `client_id`, `exp` en el futuro, `iat` no en el futuro (con unos segundos de margen) y `nonce` igual al que enviaste.

!!! warning "Configura `ES256` en tu librería"
    El discovery anuncia `RS256` en `id_token_signing_alg_values_supported`, pero el Verifier firma en `ES256`. Algunas librerías toman el algoritmo del discovery o usan `RS256` por defecto, por ejemplo Spring Security. Configura `ES256` de forma explícita.

---

## Paso 3: Lee los atributos

Con la LEARCredentialEmployee, el ID Token lleva estos atributos:

| Claim | Significado |
|---|---|
| `sub` | Email de la persona en su credencial (`mandatee.email`). |
| `email` | El mismo email. |
| `email_verified` | Siempre `true`: el email viene de una credencial firmada por su organización. |
| `given_name`, `family_name`, `name` | Nombre, apellidos y nombre completo. |
| `mandatee` | Datos de la persona: `firstName`, `lastName`, `email` e `id`. |
| `mandator` | Su organización: `organizationIdentifier` (por ejemplo `VATES-B12345678`), `organization`, `country`… |
| `power` | Sus poderes: lista de `type`, `domain`, `function` y `action`. |
| `auth_time` | Momento de la presentación. |

```json
{
  "iss": "https://<tenant>.eudistack.net/verifier",
  "sub": "maria.garcia@empresa.example",
  "aud": "<tu-client-id>",
  "iat": 1794303714,
  "exp": 1794303774,
  "auth_time": 1794303714,
  "nonce": "b8e2d1f4-3a6c-4e9b-8d70-1c5a9f2e6b48",
  "email": "maria.garcia@empresa.example",
  "email_verified": true,
  "given_name": "María",
  "family_name": "García López",
  "name": "María García López",
  "mandatee": { "firstName": "María", "lastName": "García López", "email": "maria.garcia@empresa.example", "id": "did:key:zDnae…" },
  "mandator": { "organizationIdentifier": "VATES-B12345678", "organization": "EMPRESA EJEMPLO SL", "country": "ES" },
  "power": [{ "type": "domain", "domain": "<tenant>", "function": "Onboarding", "action": ["Execute"] }]
}
```

Los datos del ejemplo son sintéticos. Lee solo los claims de esta tabla: no dependas de otros claims del token.

### Vincula el login con tu usuario

El ID Token dice quién es la persona. Tu aplicación decide si es uno de sus usuarios y qué puede hacer:

1. **Busca la cuenta por el email** (`email`), sin distinguir mayúsculas. No crees una cuenta nueva si no existe: rechaza el login.
2. **Comprueba la organización.** `mandator.organizationIdentifier` debe ser una organización que aceptas.
3. **Fija la identidad en el primer login.** Guarda `iss` y `sub` en la cuenta. En los siguientes logins, exige los mismos.
4. **Aplica tu regla de acceso.** Por ejemplo, que la cuenta esté activa o que `power` contenga el poder que exige tu aplicación.

Los detalles y los riesgos están en [Vinculación de cuentas](idp-broker.md#vinculacion-de-cuentas). Valen igual para tu aplicación que para un IdP.

### El Access Token

El Access Token es un JWT firmado con las mismas claves. Úsalo para llamar a tus propias APIs. Para validarlo, comprueba la firma en `ES256`, `iss`, `aud`, `exp` e `iat`, y que `scope` contiene `learcredential`.

Una API no puede comprobar `nonce`. Los dos tokens tienen la misma firma y el mismo `aud`, y el ID Token no lleva `scope`: sin esa comprobación, tu API aceptaría también un ID Token.

---

## Paso 4: Mantén y cierra la sesión

### Duración de los tokens

| Token | Duración | Qué hacer al caducar |
|---|---|---|
| Código de autorización | Un solo uso | Canjéalo en cuanto lo recibas. |
| ID Token | 60 segundos | Valídalo al recibirlo y abre tu propia sesión. |
| Access Token | 15 minutos | Pide uno nuevo con el Refresh Token. |
| Refresh Token | 12 horas, de un solo uso. Cada renovación da uno nuevo. | Inicia un login nuevo. |

### Guarda los tokens

- **Con servidor.** Guarda los tokens solo en el servidor. Al navegador envíale solo tu cookie de sesión, con `HttpOnly`, `Secure` y `SameSite`.
- **Sin servidor.** Guarda los tokens en memoria. No uses `localStorage` ni `sessionStorage`. En móvil, usa el almacén seguro del sistema (Keychain o Keystore).
- **Nunca** envíes el Refresh Token a tus APIs ni lo escribas en logs.

### Renueva con el Refresh Token

```http
POST /verifier/oidc/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
client_id=<tu-client-id>&
refresh_token=FvqdvpiHzeroCq4f6VVdFJ1CvfMxDdWqpMx-3k0e4PI&
client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer&
client_assertion=eyJhbGciOiJFUzI1NiIs…
```

Un cliente público omite `client_assertion_type` y `client_assertion`. Cada canje devuelve un Refresh Token nuevo: guarda siempre el último.

El ID Token de una renovación no lleva `given_name`, `family_name` ni `name`. Lee esos atributos del ID Token del login y guárdalos en tu sesión.

!!! warning "La duración máxima de la sesión la pones tú"
    - Cada Refresh Token nuevo dura 12 horas más. Fija en tu aplicación una duración máxima y pide después un login nuevo.
    - La renovación no vuelve a comprobar la credencial. Antes de una operación sensible, pide un login nuevo si el último es antiguo.
    - Un reinicio de la plataforma invalida los Refresh Tokens. Ante cualquier respuesta que no sea `200`, inicia un login nuevo.

### Cierra la sesión

Redirige el navegador al `end_session_endpoint` del discovery:

```http
GET /verifier/oidc/logout?
  id_token_hint=<último id_token>&
  post_logout_redirect_uri=https%3A%2F%2Fportal.empresa.example%2F&
  state=9c1e…
```

El Verifier vuelve a tu `post_logout_redirect_uri` con el `state`. Borra la sesión y los tokens de tu aplicación, también si el Verifier no vuelve. No registres esta URL completa en tus logs: lleva el `id_token_hint`.

---

## Errores

| Situación | Qué pasa | Qué hacer |
|---|---|---|
| `redirect_uri` que no está en tu alta | El Verifier muestra su página de error y no vuelve a tu aplicación. | Usa la dirección exacta del alta. |
| `client_id` que no existe en el tenant | `403` sin redirigir. | Revisa el `client_id` y que el discovery sea el del entorno de tu alta. |
| `state` repetido | Página de error del Verifier con `state already in use`. | Genera un `state` nuevo en cada login. |
| `scope` sin `learcredential` | Tu `redirect_uri` recibe `error=invalid_scope` con tu `state`. | Pide `openid learcredential`. |
| Sin PKCE, o con `plain` | El canje responde `400 {"error":"invalid_grant"}`. | Envía `code_challenge` con `S256` y su `code_verifier`. |
| Código ya canjeado, o `code_verifier` que no corresponde | `400 {"error":"invalid_grant"}` | Inicia un login nuevo. |
| `client_assertion` mal firmado, caducado o con otro `aud` | `401 {"error":"invalid_client"}` | Firma en `ES256` con la clave de tu JWKS, con `aud` igual al `issuer`. |
| El usuario no presenta su credencial a tiempo | Tu `redirect_uri` recibe `error=access_denied&error_description=login_timeout` con tu `state`. | Ofrece volver a intentarlo. |
| La firma del ID Token no valida | Tu librería rechaza el token. | Configura `ES256` y toma las claves del `jwks_uri`. |

??? warning "Consideraciones de seguridad"
    - Genera un `state` y un `nonce` nuevos en cada login, y compruébalos a la vuelta.
    - Valida siempre la firma y los claims del ID Token antes de abrir tu sesión.
    - Guarda la clave privada de tu cliente en un gestor de secretos. Publica en tu JWKS solo la clave pública.
    - No registres en tus logs los tokens, el `client_assertion` ni la URL de cierre de sesión.
    - No crees cuentas a partir del ID Token: rechaza el login cuando el email no es de ninguna cuenta.

---

## Del entorno de pruebas a producción

1. **Pruebas.** Comprueba el login, el canje, la validación, la vinculación con tu usuario, la renovación y el cierre de sesión.
2. **Alta de producción.** [Pide a soporte](../../support.md) el alta con tus direcciones de producción.
3. **Puesta en marcha.** Cambia el discovery y el `client_id` en tu configuración.

---

## Siguientes pasos

- Comparte la sesión entre tus aplicaciones: [SSO entre aplicaciones](../guides/sso-multi-app.md).
- Consulta los endpoints, los grants y los tokens en la [referencia de la API del Verificador](../api-reference/verifier.md).
