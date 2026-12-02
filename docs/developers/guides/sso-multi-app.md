# SSO entre aplicaciones

Con el SSO, el usuario presenta su credencial una sola vez. Después, las demás aplicaciones del mismo tenant le dejan entrar sin volver a escanear el QR. Funciona para tus aplicaciones y para las de terceros. Por ejemplo, un portal de gestión propio y el portal de un proveedor.

El Verifier mantiene una **sesión de autenticación del tenant** y la comparte con las aplicaciones que el tenant ha autorizado. El SSO no cambia el contrato OIDC que ya integraste: el login es el mismo y el Verifier decide si hace falta el QR.

[:material-file-document: **Referencia de la API del Verificador**](../api-reference/verifier.md){ .md-button .md-button--primary }
[:material-login: Login en tu aplicación](../verifier/login-app.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    Utiliza esta guía si:

    - Tu aplicación **ya inicia sesión con el Verifier** como OIDC IdP (login con credencial). Si todavía no lo hace, empieza por [Integrar con el Verificador](../verifier/index.md).
    - Quieres que tus usuarios **entren sin QR** cuando ya se identificaron en otra aplicación del mismo tenant.
    - Necesitas decidir **quién puede entrar en tu aplicación** según los poderes de su credencial.

    Si tu integración es un servicio backend sin usuario presente, consulta en su lugar [Autenticación M2M](../verifier/m2m.md).

??? info "Requisitos previos"
    - Tu aplicación, registrada como **cliente OIDC** del tenant y funcionando con el login con credencial.
    - El **SSO activado** en el tenant y tu `client_id` en su **catálogo de aplicaciones elegibles**. Lo hace el equipo de EUDIStack a petición tuya: ver [Antes de empezar](#antes-de-empezar-activa-el-sso).
    - Una **librería OIDC** que soporte authorization code con PKCE y que permita añadir `prompt` y `max_age` a la petición.

!!! abstract "En resumen"
    1. **[Pide la activación](#antes-de-empezar-activa-el-sso)** al equipo de EUDIStack con los datos de tu aplicación.
    2. **[Lanza el login OIDC estándar](#paso-1-lanza-el-login)**, sin `prompt`. Si hay sesión SSO, recibes el `code` sin QR.
    3. **[Decide el acceso con los poderes del token](#paso-2-autoriza-con-los-poderes-del-token)**. El Verifier autentica, pero no decide quién entra en tu aplicación.
    4. **[Cierra sesión a través del Verifier](#paso-3-cierra-la-sesion)** y escucha los avisos de logout de las demás aplicaciones.

!!! info "Desde la versión 3.4.0 del Verifier"
    Hasta la versión 3.3, el Verifier solo reutilizaba la sesión cuando la petición llevaba `prompt=none`. Por eso cada aplicación tenía que pedir primero el login en silencio. Desde la 3.4.0 basta con el login estándar. Si tu aplicación ya hace el intento con `prompt=none`, sigue funcionando igual.

---

## Cómo funciona

El Verifier crea la sesión SSO en el primer login con credencial, sea en la aplicación que sea. La guarda en una cookie asociada al dominio raíz del tenant. El navegador presenta esa cookie al Verifier en cada login, venga de la aplicación que venga.

```mermaid
sequenceDiagram
    autonumber
    participant App1 as Aplicación A
    participant App2 as Aplicación B
    participant Browser as Browser del usuario
    participant Verifier as EUDIStack Verifier
    participant Wallet as EUDI Wallet

    Note over App1,Wallet: 1. Primer login (idéntico al flujo estándar)
    App1->>Browser: redirige a /verifier/oidc/authorize
    Browser->>Verifier: Authorization Request
    Verifier-->>Browser: página de login + QR (+ cookie de vínculo del login)
    Browser->>Wallet: el usuario escanea el QR y presenta su credencial
    Wallet->>Verifier: respuesta de presentación válida
    Verifier-->>Browser: aviso a la página de login: login completado
    Browser->>Verifier: cierre del login (con la cookie de vínculo)
    Verifier-->>Browser: redirect a App A + code + Set-Cookie __Secure-sso-<tenant>
    App1->>Verifier: canje del code
    Verifier-->>App1: id_token (con sid y power) + access_token

    Note over App2,Verifier: 2. Segunda aplicación, mismo usuario, misma sesión de navegador
    App2->>Browser: redirige a /verifier/oidc/authorize (login estándar, sin prompt)
    Browser->>Verifier: GET /authorize (Cookie __Secure-sso-<tenant>)
    Verifier->>Verifier: sesión válida + App B en el catálogo SSO
    Verifier-->>Browser: redirect a App B + code (sin UI ni QR)
    App2->>Verifier: canje del code
    Verifier-->>App2: id_token (con sid y power) + access_token
```

Qué hace cada parte:

| Parte | Qué hace | Qué no hace |
|---|---|---|
| **Verifier** | Autentica al usuario con su credencial y mantiene la sesión SSO. En el token entrega quién es el usuario y qué poderes tiene. | Decidir si el usuario puede entrar en tu aplicación. Cerrar la sesión local de tu aplicación. |
| **Tu aplicación** | Lanza el login y decide el acceso según los poderes del token. Gestiona su propia sesión y avisa al Verifier del logout. | Leer o modificar la cookie SSO. |
| **Equipo de EUDIStack** | Activa el SSO en el tenant y da de alta tu aplicación en el catálogo. | Definir los poderes que exige tu aplicación. |

El usuario puede presentar la credencial desde el móvil. En ese caso, el Verifier emite igualmente la cookie en el navegador que inició el login. Tu aplicación no tiene que hacer nada especial: recibe el `code` en su `redirect_uri` como siempre.

---

## Antes de empezar: activa el SSO

El SSO no es autoservicio. Lo activa el equipo de EUDIStack para cada tenant y cada aplicación.

**1. Prepara los datos de tu aplicación.** [Contacta con soporte](../../support.md) y envía esta información:

| Dato | Ejemplo | Para qué sirve |
|---|---|---|
| Tenant | `miorganizacion` | La sesión SSO es por tenant. |
| Dominio raíz | `miorganizacion.eudistack.net` | Es el dominio de la cookie de sesión. El host del Verifier del tenant debe colgar de él. Si el tenant ya tiene SSO, ya está configurado. |
| `client_id` de cada aplicación | `portal-gestion` | Para darla de alta en el catálogo de aplicaciones elegibles. |
| `redirect_uri` | `https://gestion.miorganizacion.eudistack.net/callback` | Ya registrado para el login con credencial. Revísalo si ha cambiado. |
| `post_logout_redirect_uri` | `https://gestion.miorganizacion.eudistack.net/` | A dónde vuelve el usuario tras el [logout](#paso-3-cierra-la-sesion). |
| `backchannel_logout_uri` (recomendado) | `https://gestion.miorganizacion.eudistack.net/backchannel-logout` | Para recibir los logouts hechos en otras aplicaciones. HTTPS obligatorio. |
| Duración de la sesión (opcional) | 4 h de vida, 15 min de inactividad | Solo si no te sirven los [valores por defecto](#duracion-de-la-sesion). |
| Poderes que exige tu aplicación | `domain · MIORGANIZACION · Support · Read` | No lo configuramos nosotros. Pero ayuda a comprobar que tus usuarios tienen credenciales con esos poderes. Ver [Paso 2](#paso-2-autoriza-con-los-poderes-del-token). |

**2. Espera la confirmación.** El equipo activa `ssoEnabled` en el tenant y configura el dominio raíz. También da de alta tu `client_id` en el catálogo.

**3. Comprueba que funciona.** Inicia sesión en otra aplicación del catálogo y abre la tuya en el mismo navegador. Entras sin ver el QR.

!!! warning "Dar de alta una aplicación es confiarle la sesión del usuario"
    Mientras la sesión SSO esté vigente, cualquier `client_id` del catálogo obtiene un `id_token` del usuario. El usuario no vuelve a presentar su credencial ni ve ninguna pantalla. Esto aplica igual a las aplicaciones de terceros. Da de alta solo aquellas en las que confíes como en las tuyas. Cuando una aplicación deje de necesitar el acceso, pide que el equipo la retire del catálogo. El equipo de EUDIStack gestiona el catálogo.

---

## Paso 1: Lanza el login

Lanza la petición de autorización estándar (authorization code + PKCE), sin `prompt`. El Verifier decide si hace falta el QR:

```mermaid
flowchart TD
    A["Tu aplicación necesita<br>autenticar al usuario"] --> B["/authorize<br>(login estándar, sin prompt)"]
    B --> C{"¿Sesión SSO vigente<br>y tu aplicación<br>en el catálogo?"}
    C -->|sí| D["code en tu redirect_uri<br>(entra sin QR)"]
    C -->|no| E["Página de login con QR"]
    E --> D
```

```http
GET /verifier/oidc/authorize?
  response_type=code&
  client_id=portal-gestion&
  scope=openid learcredential&
  state=Xq7mZ2pL9vT4rN8sK3wY&
  redirect_uri=https://gestion.miorganizacion.eudistack.net/callback&
  code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&
  code_challenge_method=S256
```

Canjea el `code` en el endpoint de token como en el login con credencial. Recibes un `id_token` y un `access_token`. Guarda el `sid` del `id_token`: lo necesitarás para el [logout](#paso-3-cierra-la-sesion).

!!! warning "Genera un `state` nuevo y aleatorio en cada petición"
    El Verifier identifica cada login en curso por su `state`. Un login con QR puede estar en curso hasta 10 minutos. Si tu aplicación lanza un login con QR con un `state` que todavía está en curso, el Verifier lo rechaza. Responde con `invalid_request: state already in use` y muestra su página de error. En un tenant con SSO, el Verifier admite una excepción: el reintento desde el mismo navegador, con el mismo `client_id` y el mismo `redirect_uri`. Las librerías OIDC habituales ya generan un `state` distinto en cada petición. No uses valores fijos ni predecibles.

### Comportamiento según `prompt`

| `prompt` | Sesión SSO reutilizable | Sin sesión reutilizable |
|---|---|---|
| Ausente | `code` sin QR | Login con QR, como siempre |
| `none` | `code` sin QR | `error=login_required` o `error=interaction_required`, sin mostrar ninguna pantalla ([ver abajo](#opcional-comprobar-la-sesion-con-promptnone)) |
| `login` | Login con QR: el usuario presenta su credencial de nuevo. El Verifier sustituye la sesión SSO por una nueva, con otro `sid` | Login con QR |
| `none` junto a otro valor (p.ej. `none login`) | `error=invalid_request` | `error=invalid_request` |

La sesión es **reutilizable** cuando cumple todas estas condiciones:

- El navegador presenta una sesión SSO vigente del tenant.
- Tu `client_id` está en el catálogo.
- Si envías `max_age`, la sesión es más reciente que ese límite.

El Verifier trata como ausentes los valores de `prompt` que no soporta (`consent`, `select_account`).

Una petición puede llevar un request object (`request` o `request_uri`). En ese caso, el Verifier lee `prompt` y `max_age` **solo** de los claims del JWT firmado (RFC 9101 §6.3). Ignora los de la query.

### Forzar una autenticación nueva

Antes de una operación sensible puedes exigir que el usuario presente su credencial aunque haya sesión SSO:

- **Siempre:** añade `prompt=login`. El Verifier muestra siempre el QR.
- **Si el login es antiguo:** añade `max_age=<segundos>`. El Verifier muestra el QR si el login con credencial es más antiguo que ese número de segundos. El valor debe ser un entero no negativo. Un valor mal formado (negativo, decimal o no numérico) recibe `error=invalid_request`. El Verifier ignora un valor mayor de 86400 (24 horas).

En ambos casos, el `id_token` trae el `auth_time` del login con credencial. Así también puedes comprobar la antigüedad tú mismo. Tras el nuevo login, el Verifier sustituye la sesión SSO anterior por una nueva con otro `sid`. Ver la [limitación actual del logout](#3b-el-usuario-cierra-sesion-en-otra-aplicacion).

### Opcional: comprobar la sesión con `prompt=none`

Con `prompt=none` el Verifier nunca muestra pantallas ni QR: resuelve la petición en el momento o devuelve un error de inmediato. Solo te hace falta si quieres saber, al arrancar tu aplicación, si el usuario tiene sesión. Y si no la tiene, no quieres **llevarlo a la página de login**. Por ejemplo, para mostrar una portada pública con un botón "Entrar". Si tu aplicación lleva al login nada más arrancar, no lo necesitas.

Añade `prompt=none` a la petición anterior y gestiona la respuesta:

| Resultado | Qué significa | Qué hace tu aplicación |
|---|---|---|
| `?code=...` | Hay sesión SSO vigente y tu aplicación está en el catálogo. | Canjea el `code` como en el flujo normal. |
| `?error=login_required` | No hay sesión SSO utilizable: nunca se estableció, caducó o es de otro tenant. También si es más antigua que el `max_age` que enviaste o si el tenant no tiene SSO. | Trata al usuario como no autenticado. Cuando tenga que entrar, lanza el login sin `prompt`. |
| `?error=interaction_required` | Hay sesión SSO vigente, pero tu `client_id` no está en el catálogo. | Igual que `login_required`, y revisa los [requisitos](#antes-de-empezar-activa-el-sso). |

!!! warning "Un solo intento, con redirección de página completa"
    Lanza el intento con `prompt=none` **una sola vez** por carga de la aplicación. Guarda una marca, por ejemplo en `sessionStorage`. Así no entras en un bucle de redirecciones si el Verifier responde con error. Haz el intento con una redirección normal del navegador. El Verifier no permite cargar sus páginas dentro de un iframe. Si tu librería OIDC hace el login silencioso en un iframe oculto (*silent renew*), desactívalo.

---

## Paso 2: Autoriza con los poderes del token

El Verifier **autentica** al usuario. En el login con QR comprueba tres cosas: que su credencial es válida, que la emitió un emisor de confianza y que no está revocada. **No decide** si el usuario puede entrar en tu aplicación. Cualquier persona con una credencial válida del tenant puede completar el login. Con SSO, además, lo hará sin QR. Cada aplicación decide quién entra y qué puede hacer, según los poderes que trae el token.

!!! warning "Al reutilizar la sesión no se vuelve a comprobar la credencial"
    Cuando el usuario entra por SSO, el Verifier entrega los datos de la credencial. Son los datos tal como los comprobó en el login con QR. No vuelve a comprobar si la credencial se ha revocado o ha caducado desde entonces. Si una operación necesita esa comprobación reciente, fuerza un login nuevo con `prompt=login` o `max_age`.

### Dónde vienen los poderes

Los poderes van en el claim `power`, tanto en el `id_token` como en el `access_token`. Es la lista de poderes del mandato de la credencial, tal como la firmó el emisor:

```json
{
  "iss": "https://miorganizacion.eudistack.net/verifier",
  "sub": "juan.garcia@empresa.com",
  "aud": "portal-gestion",
  "sid": "lB5MkWLQFqqjC46kaVZaPc2Hj8hfmJSdmDusGH6FV2k",
  "mandator": {
    "organization": "Empresa S.A.",
    "organizationIdentifier": "VATES-12345678",
    "country": "ES"
  },
  "power": [
    { "type": "domain", "domain": "MIORGANIZACION", "function": "Onboarding", "action": ["Execute"] },
    { "type": "domain", "domain": "MIORGANIZACION", "function": "Support", "action": ["Read", "Create"] }
  ]
}
```

`mandator` es la organización que da los poderes. `mandatee` (no aparece en el ejemplo) es la persona que los recibe.

### Cómo se lee un poder

Un poder dice qué puede hacer quien lo tiene y dónde. Tiene cuatro partes:

| Campo | Qué dice | Ejemplo |
|---|---|---|
| `type` | Sobre qué se ejerce. `organization`: gobernar el propio tenant u organización. `domain`: actuar dentro de él en nombre de la organización del usuario. | `domain` |
| `domain` | A qué tenant u organización se aplica. | `MIORGANIZACION` |
| `function` | Sobre qué área actúa. Cada aplicación define las suyas. | `Support` |
| `action` | Qué operaciones permite en esa área. Puede ser un texto o una lista. | `["Read", "Create"]` |

El ejemplo anterior se lee: *Juan puede leer y crear en el área Support del tenant MIORGANIZACION, en nombre de Empresa S.A.*

### Qué comprueba tu aplicación

1. **Valida el token antes de leerlo.** Comprueba la firma con las claves del `jwks_uri` del Verifier. Comprueba también `iss`, `aud` (tu `client_id`) y `exp`. Un poder que no viene en un token firmado no vale nada.
2. **Busca un poder que encaje.** Recorre `power` y busca un poder que cumpla estas condiciones:

    - Su `domain` es tu tenant u organización. Compáralo **sin distinguir mayúsculas**: `MIORGANIZACION` y `miorganizacion` son el mismo.
    - Su `function` y su `action` son las que exige la operación.

    Trata `action` como lista aunque llegue como texto.

3. **Si no lo encuentra, deniega.** El usuario está autenticado, pero no autorizado. Muéstrale un mensaje de acceso denegado. No lo devuelvas al login: entraría de nuevo sin QR y el resultado sería el mismo.
4. **Haz la comprobación en el backend.** Antes de cada operación, comprueba los poderes del `access_token` en tu API. En una aplicación de una sola página, usa el `id_token` para mostrar u ocultar opciones.

La misma comprobación en Java:

```java
boolean hasPower(List<Map<String, Object>> powers, String tenant, String function, String action) {
    return powers.stream().anyMatch(p ->
        tenant.equalsIgnoreCase((String) p.get("domain"))
            && function.equals(p.get("function"))
            && asList(p.get("action")).contains(action));
}

List<?> asList(Object value) {
    return value instanceof List<?> list ? list : List.of(value);
}
```

Y en TypeScript:

```typescript
function hasPower(powers: Power[], tenant: string, fn: string, action: string): boolean {
  return powers.some(p =>
    p.domain?.toLowerCase() === tenant.toLowerCase()
      && p.function === fn
      && [p.action].flat().includes(action));
}
```

!!! tip "Define los poderes de tu aplicación y publícalos"
    Tú decides los valores de `function` y `action` que exige cada operación. Publícalos. Así el administrador del tenant sabe qué poderes debe poner en las credenciales de tus usuarios. Por ejemplo: «para abrir incidencias, `domain · <tenant> · Support · Create`».

??? note "Credenciales con campos `tmf_`"
    Algunas credenciales antiguas traen los campos del poder con el prefijo `tmf_` (`tmf_type`, `tmf_domain`, `tmf_function`, `tmf_action`). El Verifier los entrega tal como vienen en la credencial. Si tus usuarios pueden tener credenciales de ese tipo, lee también esos nombres.

---

## Paso 3: Cierra la sesión

Hay dos sesiones, y cada una la controla alguien distinto:

| | Sesión de tu aplicación | Sesión SSO del tenant |
|---|---|---|
| **Quién la controla** | Tu aplicación | El Verifier |
| **Para qué sirve** | Saber si el usuario está dentro de tu aplicación | Saber si el usuario puede entrar en otras aplicaciones sin escanear el QR |
| **Cuándo termina** | Cuando tu aplicación la cierra o caduca, según tu configuración | Al hacer logout en cualquier aplicación, o al caducar (ver [Duración de la sesión](#duracion-de-la-sesion)) |

El Verifier no puede cerrar la sesión de tu aplicación. Por eso el logout tiene dos partes:

| Situación | Qué hace tu aplicación | ¿Obligatorio? |
|---|---|---|
| El usuario cierra sesión **en tu aplicación** | Redirigirlo al endpoint de logout del Verifier ([3a](#3a-el-usuario-cierra-sesion-en-tu-aplicacion)) | Sí |
| El usuario cierra sesión **en otra aplicación** | Recibir el aviso del Verifier y cerrar su sesión local ([3b](#3b-el-usuario-cierra-sesion-en-otra-aplicacion)) | Recomendado |

### 3a. El usuario cierra sesión en tu aplicación

1. Borra tu sesión local.
2. Redirige al usuario al endpoint de logout del Verifier (OIDC RP-Initiated Logout 1.0):

    ```http
    GET /verifier/oidc/logout?
      id_token_hint=<id_token que recibiste>&
      post_logout_redirect_uri=https://gestion.miorganizacion.eudistack.net/
    ```

3. El Verifier cierra la sesión SSO al instante. Avisa a las demás aplicaciones que usaron la sesión (ver [3b](#3b-el-usuario-cierra-sesion-en-otra-aplicacion)). Devuelve al usuario a tu `post_logout_redirect_uri`, que debe estar registrado para tu `client_id`.

!!! warning "Borrar solo tu sesión local no cierra el SSO"
    Si tu aplicación se salta el paso 2, la sesión SSO sigue vigente. El siguiente login da acceso otra vez al usuario sin pedirle la credencial.

### 3b. El usuario cierra sesión en otra aplicación

El Verifier avisa a tu aplicación con OIDC Back-Channel Logout 1.0: una llamada de servidor a servidor a tu `backchannel_logout_uri`, sin pasar por el navegador del usuario.

```mermaid
sequenceDiagram
    autonumber
    participant AppA as Aplicación A
    participant Verifier as EUDIStack Verifier
    participant AppB as Tu aplicación

    AppA->>Verifier: GET /oidc/logout (el usuario cierra sesión en A)
    Verifier->>Verifier: cierra la sesión SSO
    Verifier->>AppB: POST backchannel_logout_uri (logout_token)
    AppB->>AppB: cierra la sesión local de ese sid
    AppB-->>Verifier: 200 OK
```

Tu endpoint recibe un `POST` con el `logout_token` en el cuerpo (ver [Contenido del logout_token](#contenido-del-logout_token)). Tu endpoint debe:

1. **Validar el token.** Comprueba estos puntos:

    - La firma, con las claves del `jwks_uri` del Verifier.
    - La cabecera `typ=logout+jwt`.
    - `iss` y `aud` (tu `client_id`).
    - `exp`. El token caduca a los 2 minutos.
    - Que `events` contiene `http://schemas.openid.net/event/backchannel-logout`.

2. **Cerrar la sesión local** asociada al `sid`. Es el mismo `sid` que recibiste en el `id_token`.
3. **Responder `200 OK` en menos de 5 segundos.** El Verifier trata cualquier otra respuesta como un fallo y reintenta la entrega.

La aplicación que inició el logout no recibe este aviso.

!!! warning "Limitación actual: no todas las aplicaciones reciben el aviso"
    El Verifier avisa a las aplicaciones que entraron **reutilizando la sesión**, con o sin `prompt=none`. Hoy hay tres casos en los que una aplicación no recibe el `logout_token`:

    - **La aplicación del login con QR** no queda registrada como destinataria. Es la aplicación que creó la sesión SSO. Sí queda registrada si después vuelve a entrar reutilizando la sesión.
    - **Una aplicación que entra por SSO menos de 1 minuto después** del login o de la última reutilización tampoco queda registrada.
    - **Tras un login nuevo con QR**, el Verifier sustituye la sesión anterior por otra con un `sid` distinto. Ese login nuevo ocurre con `prompt=login`, con `max_age` o en una aplicación fuera del catálogo. Las aplicaciones que tenían el `sid` anterior no reciben aviso.

    Hasta la corrección de esta limitación, estas aplicaciones solo se enteran del logout cuando caduca su sesión local. Usa una sesión local corta si tu aplicación maneja datos sensibles.

??? warning "Si tu aplicación no escucha el aviso, el usuario sigue dentro"
    El `backchannel_logout_uri` es opcional. Pero sin él, tu aplicación no se entera de los logouts hechos en otras. Si el usuario cierra sesión en otra aplicación del tenant:

    - **Sigue dentro de tu aplicación** hasta que caduque tu sesión local o cierre sesión también en ella.
    - Cuando tu sesión local caduca, el siguiente login le muestra el QR (con `prompt=none`, recibes `login_required`). Así, el logout acaba afectando a tu aplicación, pero tarde.
    - **El Verifier no revoca los tokens ya emitidos.** Tu `access_token` sigue siendo válido hasta que expire. Por eso tampoco sirve para detectar el logout.

    Esto es un riesgo si otra persona usa el mismo equipo después. El usuario cree que cerró sesión, pero esa persona sigue teniendo acceso a tu aplicación. Si tu aplicación maneja datos sensibles, publica el `backchannel_logout_uri`.

---

## Errores

Toda respuesta del Verifier en tu `redirect_uri`, de éxito o de error, conserva la query que ya tenga el `redirect_uri` registrado. Además, añade `state` (el de tu petición) e `iss`. En caso de error, añade también `error` y `error_description`:

| `error` | Causa | Qué hacer |
|---|---|---|
| `login_required` | Con `prompt=none`: no hay sesión SSO utilizable. | Trata al usuario como no autenticado. |
| `interaction_required` | Con `prompt=none`: hay sesión, pero tu `client_id` no está en el catálogo. | Igual que con `login_required`. Revisa el alta en el catálogo. |
| `invalid_request` | `prompt` combina `none` con otro valor, o `max_age` está mal formado. | Corrige la petición. |
| `access_denied` | En el login con QR: el usuario no presentó la credencial a tiempo (120 segundos por defecto). O, en un tenant con SSO, el login no se cerró en el navegador que lo inició. Las causas son cookies bloqueadas o un login completado desde otro navegador. El Verifier no entrega ni el `code` ni la sesión SSO. | Trátalo como un login fallido y ofrece reintentarlo. |

`error_description` es un texto fijo en inglés (p.ej. `max_age must be a non-negative integer`). Es informativo: no lo muestres tal cual al usuario.

`iss` (RFC 9207) es el `issuer` que publica el discovery del Verifier del tenant (`/.well-known/openid-configuration`). Si tu aplicación trabaja con varios servidores de autorización, compáralo con ese `issuer` para detectar ataques de mezcla (*mix-up*). Si no, puedes ignorarlo.

Una petición puede no superar la validación del cliente, del `redirect_uri` registrado o del request object. En ese caso, el Verifier responde con un error propio y **nunca** redirige a tu `redirect_uri`. Un `client_id` desconocido recibe un error HTTP 400. Un `redirect_uri` no registrado o un request object incoherente reciben la página de error del Verifier.

??? question "Solución de problemas"

    | Síntoma | Causa probable | Resolución |
    |---|---|---|
    | Tu aplicación muestra siempre el QR (o recibe `interaction_required`) | Tu `client_id` no está en el catálogo, o no coincide exactamente (mayúsculas incluidas) | Pide el alta al equipo de EUDIStack y comprueba el `client_id` de la petición |
    | Tu aplicación muestra el QR aunque el usuario acaba de entrar en otra (o recibe `login_required`) | El SSO no está activado en el tenant. O el host de su Verifier no cuelga del dominio raíz configurado y el navegador no envía la cookie | Pide al equipo de EUDIStack que revise la configuración del SSO del tenant |
    | El usuario entra sin QR pero tu aplicación le deniega el acceso | Su credencial no tiene el poder que exige tu aplicación | Es el comportamiento esperado: el administrador del tenant debe emitirle una credencial con ese poder |
    | Tras denegar el acceso, la aplicación entra en un bucle de redirecciones | Al denegar, la aplicación vuelve a lanzar el login, que entra otra vez sin QR | Al denegar, muestra un mensaje de acceso denegado. No relances el login |
    | `invalid_request: state already in use` | Tu aplicación reutiliza un `state` de un login con QR en curso | Genera un `state` aleatorio en cada petición |
    | El usuario cerró sesión en otra aplicación y sigue dentro de la tuya | No tienes `backchannel_logout_uri`, o tu aplicación está en uno de los casos de la [limitación actual](#3b-el-usuario-cierra-sesion-en-otra-aplicacion) | Publica el `backchannel_logout_uri` y usa una sesión local corta |
    | Los usuarios tienen que volver a escanear el QR más a menudo de lo esperado | La sesión caducó por inactividad, o alguna aplicación envía `prompt=login` o un `max_age` corto | Revisa la [duración de la sesión](#duracion-de-la-sesion) y los parámetros de tus peticiones |

??? warning "Consideraciones de seguridad"
    - **Cookie de sesión.** Su nombre es `__Secure-sso-<tenant>`. El Verifier la emite con `Secure`, `HttpOnly`, `SameSite=Lax` y `Domain=<dominio raíz del tenant>`. Es un identificador opaco de 256 bits, no un JWT: no contiene datos del usuario ni de la credencial. Solo la gestiona el Verifier. Tu aplicación nunca la lee ni la modifica.
    - **Cookie de vínculo del login.** Al mostrar el QR, el Verifier emite además `__Host-sso-tx`. Sus atributos son `Secure`, `HttpOnly`, `SameSite=Lax` y sin `Domain` (solo para el host del Verifier). Su vida es de 10 minutos. La cookie liga el login al navegador que lo inició. El Verifier solo crea la sesión SSO y entrega el `code` a ese navegador. Así, quien observe el login desde fuera no puede apropiarse de él. Tu aplicación tampoco gestiona esta cookie.
    - **Aislamiento por tenant.** El Verifier nunca reutiliza una sesión SSO de un tenant en otro, aunque compartan navegador. En ese caso, el login muestra el QR (con `prompt=none`, el Verifier responde `login_required`).
    - **La reutilización exige una petición validada.** El Verifier comprueba el cliente, el `redirect_uri` registrado y el scope. Si hay request object, comprueba también su firma. Solo después decide si reutiliza la sesión. Así, una petición mal formada nunca obtiene un `code` por SSO.
    - **Los errores de una aplicación no afectan a las demás.** Puede que tu aplicación no esté en el catálogo. Puede que envíe una petición mal formada. En ambos casos, la sesión SSO del usuario sigue intacta para el resto.
    - **El SSO no da acceso por sí mismo.** Entrar sin QR no significa estar autorizado: comprueba siempre los poderes del token en tu backend.

---

## Referencia

### Contenido del id_token

En un tenant con SSO activado, el `id_token` incluye el claim `sid` en **cualquier** login. Lo incluye tanto en el primero, con QR, como en los que reutilizan la sesión. Los claims relevantes para el SSO:

```json
{
  "iss": "https://miorganizacion.eudistack.net/verifier",
  "sub": "juan.garcia@empresa.com",
  "aud": "portal-gestion",
  "sid": "lB5MkWLQFqqjC46kaVZaPc2Hj8hfmJSdmDusGH6FV2k",
  "auth_time": 1715000000,
  "acr": "0",
  "power": [ { "type": "domain", "domain": "MIORGANIZACION", "function": "Support", "action": ["Read"] } ]
}
```

| Claim | Qué es |
|---|---|
| `sid` | Identifica la sesión SSO compartida. Todas las aplicaciones que usan la sesión reciben el mismo valor, también la del primer login. Es el mismo valor que llega en el `logout_token`. **Trátalo como un secreto**: hoy coincide con el valor de la cookie de sesión SSO. No lo expongas en URLs, logs ni en el navegador. |
| `auth_time` | El momento del login con credencial. No cambia en los logins que reutilizan la sesión. |
| `acr` | Vale siempre `"0"`: el Verifier no declara un nivel de garantía en el `id_token`. |
| `power` | Los poderes del mandato. Ver [Paso 2](#paso-2-autoriza-con-los-poderes-del-token). |

### Contenido del logout_token

La petición que recibe tu `backchannel_logout_uri`:

```http
POST /backchannel-logout
Host: gestion.miorganizacion.eudistack.net
Content-Type: application/x-www-form-urlencoded

logout_token=eyJ...
```

El `logout_token` decodificado:

```json
{
  "iss": "https://miorganizacion.eudistack.net/verifier",
  "aud": "portal-gestion",
  "sid": "lB5MkWLQFqqjC46kaVZaPc2Hj8hfmJSdmDusGH6FV2k",
  "iat": 1715003600,
  "exp": 1715003720,
  "jti": "5b0c6e2a-8d1f-4a7e-9c3b-2f6d1e8a4b90",
  "events": { "http://schemas.openid.net/event/backchannel-logout": {} }
}
```

### Duración de la sesión

La sesión SSO caduca en cuanto llega a **cualquiera** de estos dos límites. El equipo de EUDIStack puede ajustar los valores por defecto de cada tenant dentro del rango, si se lo pides:

| Límite | Por defecto | Rango configurable |
|---|---|---|
| Tiempo de vida absoluto | 8 horas desde el login | 1 h – 24 h |
| Inactividad | 30 minutos sin uso | 5 min – 60 min |

Tras la caducidad, el login vuelve a mostrar el QR (y `prompt=none` recibe `login_required`). Tu aplicación debe estar preparada para ello en cualquier momento, no solo en el primer acceso del día.

---

## Siguientes pasos

- Revisa el login con credencial de tu aplicación: [Login en tu aplicación](../verifier/login-app.md).
- Consulta los endpoints y los tokens en la [referencia de la API del Verificador](../api-reference/verifier.md).
