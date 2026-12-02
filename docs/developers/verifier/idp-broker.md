# Tu IdP como broker

Tus aplicaciones ya inician sesión con tu IdP (Keycloak, Okta, Entra ID, Authentik…). Registras el Verifier en tu IdP como **proveedor de identidad externo** OpenID Connect. El usuario elige "Entrar con credencial", presenta su credencial al Verifier y vuelve a tu IdP. Tu IdP vincula ese login con la cuenta del usuario y abre su propia sesión.

Tus aplicaciones no cambian: siguen hablando con tu IdP. Para el Verifier, tu IdP es un cliente confidencial más.

[:material-file-document: **Referencia de la API del Verificador**](../api-reference/verifier.md){ .md-button .md-button--primary }
[:material-login: Login en tu aplicación](login-app.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Tus aplicaciones ya inician sesión con tu IdP: Keycloak, Okta, Entra ID, Authentik…
    - Quieres ofrecer "Entrar con credencial" sin cambiar tus aplicaciones.
    - Si tu aplicación no usa un IdP propio, sigue [Login en tu aplicación](login-app.md).

??? info "Requisitos previos"
    - Tu IdP, **dado de alta como cliente confidencial** del tenant. Ver [el alta](index.md#el-alta-como-cliente).
    - Un IdP que admita proveedores OIDC externos con PKCE `S256`, `private_key_jwt` y firmas `ES256`. Ver [Compatibilidad por IdP](#compatibilidad-por-idp).
    - Las cuentas de tus usuarios, ya creadas en tu IdP con su email.

!!! abstract "En resumen"
    1. **[Pide el alta](index.md#el-alta-como-cliente)** de tu IdP como cliente confidencial.
    2. **[Configura el proveedor externo](#configuracion-comun)** con `private_key_jwt`, PKCE y `ES256`.
    3. **[Vincula cada login](#vinculacion-de-cuentas)** solo con cuentas que ya existen, por email.
    4. **[Aplica tu regla de acceso](#tu-regla-de-acceso)** en cada login.

---

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant App as Tu aplicación
    participant IdP as Tu IdP
    participant Verifier as Verifier de EUDIStack
    participant Wallet as Wallet

    App->>IdP: Login OIDC normal
    IdP->>Verifier: Redirige a /verifier/oidc/authorize
    Wallet->>Verifier: Presenta la credencial
    Verifier-->>IdP: Vuelve con el código
    IdP->>Verifier: Canjea el código (private_key_jwt)
    Verifier-->>IdP: ID Token con los atributos
    IdP->>IdP: Vincula el login con la cuenta del usuario
    IdP-->>App: Tokens de tu IdP
```

---

## Configuración común

Sea cual sea tu IdP, configura el proveedor externo así:

| Opción | Valor |
|---|---|
| Discovery | La dirección de discovery de la respuesta al alta. |
| Client ID | El `client_id` del alta. |
| Autenticación del cliente | `private_key_jwt`, firmado en `ES256` con una clave de tu IdP. Publica su clave pública en el JWKS que enviaste en el alta. |
| PKCE | Activado, `S256`. |
| Scopes | `openid learcredential` |
| Validación de firma | Activada, con el `jwks_uri` del discovery y `ES256`. |
| Userinfo | Desactivado: los atributos llegan en el ID Token. |
| Alta automática de usuarios | **Desactivada.** Ver [Vinculación de cuentas](#vinculacion-de-cuentas). |
| Vinculación | Con la cuenta que ya existe y tiene el mismo email. |

---

## Vinculación de cuentas

La vinculación (account linking) une el login con credencial a una cuenta de tu IdP. Es la decisión de seguridad más importante de esta integración: si vinculas mal, una persona entra en la cuenta de otra.

### Las reglas

1. **Vincula por email.** El ID Token lleva `email` y `email_verified: true`. El email viene de la credencial de la persona, firmada por su organización. Compáralo con el email de la cuenta, sin distinguir mayúsculas.
2. **Vincula solo con cuentas que ya existen.** Desactiva el alta automática. Un login cuyo email no es de ninguna cuenta termina en una página de denegación. Así, solo entran las personas que tu organización ha dado de alta.
3. **Comprueba la organización.** `mandator.organizationIdentifier` debe ser una organización que aceptas. El Verifier acepta las credenciales de cualquier emisor de confianza del tenant, no solo las de tu organización.
4. **Fija la identidad en el primer login.** Tu IdP guarda el par `(iss, sub)` del Verifier en la cuenta. Los siguientes logins entran por ese par, no por el email.
5. **No permitas que el usuario vincule otras identidades** desde la consola de su cuenta. Un administrador puede desvincular una identidad cuando haga falta.
6. **Desactiva la cuenta en la baja.** Si tu organización reasigna el email de un antiguo empleado, la persona nueva entraría en la cuenta antigua.

### Qué hacer en cada caso

| Situación | Resultado |
|---|---|
| Hay una cuenta con ese email y la organización es aceptada | Se vincula y el usuario entra. |
| No hay ninguna cuenta con ese email | Se deniega el login. No se crea una cuenta. |
| La organización de la credencial no es aceptada | Se deniega el login. |
| La cuenta ya está vinculada a otra identidad del Verifier | Se deniega el login. Un administrador revisa el caso. |
| El email de la persona cambia en su credencial | El login entra por `(iss, sub)` vinculado. Actualiza el email de la cuenta si tu IdP sincroniza atributos. |

### Tu regla de acceso

La vinculación dice quién es la persona. Qué puede hacer lo decide tu IdP o tu aplicación: con grupos y roles de tu IdP, o con los poderes (`power`) del ID Token. Aplica la regla en cada login, no solo en el primero.

---

## Compatibilidad por IdP

| IdP | Proveedor OIDC externo | `private_key_jwt` | Vincular solo con cuentas existentes | Estado |
|---|---|---|---|---|
| **[Keycloak](#keycloak)** | Sí | Sí | Sí | Probado en parte con Keycloak 26.4.0 |
| **[Okta](#okta)** | Sí | Sí, según su documentación | Sí, según su documentación | Sin probar |
| **[Authentik](#authentik)** | Sí | No, según su documentación: se autentica con secreto | Sí | No disponible hoy |
| **[Entra ID](#entra-id)** | Solo en Entra External ID | No, según su documentación: admite `client_secret_post` y `client_secret_jwt` | Sí | No disponible hoy |

El Verifier no reparte secretos de cliente hoy. Por eso Authentik y Entra ID no se pueden integrar todavía. Si necesitas uno de ellos, [escríbenos](../../support.md): lo tenemos en cuenta para la próxima versión.

---

## Keycloak

!!! note "Qué está probado"
    - **Probado con Keycloak 26.4.0:** el proveedor y el login (pasos 1, 2, 3, 5, 7 y 8).
    - **Probado con Keycloak 26.x en una integración real del entorno de pruebas:** `private_key_jwt` en `ES256`, PKCE `S256`, la validación de la firma y el flujo del paso 4. Ese flujo vincula solo con cuentas que ya existen y no crea ninguna. En esa integración, la vinculación usa un identificador de la cuenta que no es el email, con *Trust Email* desactivado.
    - **Sin probar:** la vinculación por email, *Trust Email* activado y el paso 6. Siguen la documentación de Keycloak.

    Con otra versión, los nombres de las opciones pueden cambiar. Compruébalo todo en el entorno de pruebas.

1. **Clave del realm.** En *Realm settings › Keys*, añade un proveedor `ecdsa-generated` con la curva P-256 (`ES256`). Con ella Keycloak se autentica ante el Verifier.
2. **Alta.** Envía estos datos, donde `<alias>` es el nombre que darás al proveedor:

    - URL de claves: `https://<tu-keycloak>/realms/<realm>/protocol/openid-connect/certs`
    - `redirect_uri`: `https://<tu-keycloak>/realms/<realm>/broker/<alias>/endpoint`
    - `post_logout_redirect_uri`: `https://<tu-keycloak>/realms/<realm>/broker/<alias>/endpoint/logout_response`

3. **Proveedor.** En *Identity providers*, añade *OpenID Connect v1.0*:

    | Campo | Valor |
    |---|---|
    | Alias | El de la `redirect_uri`, por ejemplo `eudistack` |
    | Discovery endpoint | La dirección de discovery del alta |
    | Client authentication | *JWT signed with private key* |
    | Client assertion signature algorithm | `ES256` |
    | Client ID | El `client_id` del alta |
    | Use PKCE | Activado, método `S256` |
    | Validate signatures | Activado, con *Use JWKS URL* |
    | Scopes | `openid learcredential` |
    | Trust Email | Activado |
    | Store tokens | Desactivado |
    | Sync mode | *Force*, para actualizar los atributos en cada login |
    | Disable user info | Activado |

4. **Primer login: vincular solo con cuentas existentes.** En *Authentication*, crea un flujo de tipo *basic flow*, por ejemplo `eudistack first login`, con dos pasos en *Required*:

    - *Detect Existing Broker User*: busca la cuenta con el mismo email.
    - *Automatically Set Existing User*: la vincula sin preguntar.

    Selecciónalo en el *First login flow override* del proveedor. Si no hay ninguna cuenta con ese email, el login termina en error y Keycloak no crea ninguna cuenta.

5. **Sin autovinculación.** En *Realm settings › Login*, desactiva *User registration* y *Edit username*. En *Realm settings › User registration › Default roles*, quita `manage-account`. No asignes `manage-account` ni `manage-account-links` por otra vía.

    !!! warning "Enlaces después del primer login"
        Con `manage-account`, una cuenta puede enlazar otra identidad desde la consola de cuenta o desde otra aplicación del realm. Desactivar la consola de cuenta no lo impide.

6. **Atributos.** En *Mappers* del proveedor, añade un *Attribute Importer* para la organización: claim `mandator.organizationIdentifier`, atributo `organization_identifier`. Así tu regla de acceso puede leerla.
7. **Login de tus aplicaciones solo con credencial (opcional).** En *Authentication*, crea un flujo con un único paso *Identity Provider Redirector* en *Required*, con el alias del proveedor como *Default Identity Provider*. Selecciónalo como *Browser Flow* en *Advanced › Authentication flow overrides* de cada aplicación.

    !!! warning "Si el realm tiene otros proveedores"
        El *Identity Provider Redirector* hace caso del parámetro `kc_idp_hint` antes que del proveedor por defecto. Quien lance el login puede elegir otro proveedor y entrar sin presentar la credencial.

8. **Cierre de sesión.** Usa el cierre de sesión de Keycloak: pasa por el Verifier y vuelve a tu aplicación. Borra la sesión de tu aplicación antes de redirigir: si el Verifier ya no conserva la sesión, el navegador no vuelve.

---

## Okta

!!! warning "Sin probar"
    Esta configuración sale de la documentación de Okta. No la hemos probado contra el Verifier.

- **Proveedor.** Añade un *Identity Provider* de tipo *OpenID Connect* con el `client_id` del alta, los endpoints del discovery y los scopes `openid learcredential`.
- **Autenticación del cliente.** Okta admite `private_key_jwt` hacia un IdP OIDC (`token_endpoint_auth_method: private_key_jwt`). Envía en el alta la URL de la clave pública de Okta y su algoritmo.
- **Vinculación.** *Account Link Policy* en *Automatic*: Okta busca la cuenta cuyo usuario coincide con el email del ID Token. *IdP username*: `idpuser.email`.
- **Sin alta automática.** *JIT provisioning* desactivado: un email sin cuenta no entra.

---

## Authentik

!!! info "No disponible hoy"
    Según su documentación, la fuente OAuth de Authentik se autentica con un secreto de cliente. El Verifier no reparte secretos hoy.

Cuando esté disponible, la configuración es una fuente *OpenID Connect* con:

- *User matching mode*: enlazar por email (`email_link`), con las cuentas ya creadas.
- *Enrollment flow*: un flujo con una etapa de denegación, para que un email sin cuenta no cree una cuenta.
- PKCE `S256`, scopes `learcredential` y sin URL de perfil.

---

## Entra ID

!!! info "No disponible hoy"
    Según la documentación de Microsoft, un proveedor OIDC personalizado solo existe en **Entra External ID** (tenants de clientes). Admite `client_secret_post` y `client_secret_jwt`, no `private_key_jwt`. El Verifier no reparte secretos hoy.

Entra External ID exige además el claim `email` en el ID Token. El Verifier lo envía con la LEARCredentialEmployee.

---

??? warning "Consideraciones de seguridad"
    - No actives el alta automática de usuarios: un email sin cuenta termina en una denegación.
    - Comprueba la organización (`mandator.organizationIdentifier`) en cada login.
    - No permitas que el usuario enlace otras identidades desde la consola de su cuenta.
    - Guarda la clave privada de tu IdP en su almacén de claves. Publica solo la clave pública.
    - Desactiva la cuenta cuando la persona deja tu organización.

---

## Siguientes pasos

- Mira qué atributos lleva el ID Token: [Lee los atributos](login-app.md#paso-3-lee-los-atributos).
- Consulta los endpoints y los tokens en la [referencia de la API del Verificador](../api-reference/verifier.md).
- Cuando termines las pruebas, pide [el alta de producción](login-app.md#del-entorno-de-pruebas-a-produccion).
