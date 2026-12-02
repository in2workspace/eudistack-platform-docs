# Integrar con el Verificador

El Verificador (Verifier) de EUDIStack es un proveedor de identidad OpenID Connect. Tus usuarios inician sesión presentando una credencial verificable desde su wallet, sin usuario ni contraseña. El Verifier comprueba la credencial y entrega a tu sistema un ID Token con los atributos verificados.

---

## Qué puedes hacer

| Operación | Para qué | Guía |
|---|---|---|
| **Login en tu aplicación** | Tus usuarios entran en tu aplicación con su credencial, sin contraseña. | [Login en tu aplicación](login-app.md) |
| **Login en tu IdP** | Tu IdP ofrece "Entrar con credencial" y vincula el login con la cuenta del usuario. | [Tu IdP como broker](idp-broker.md) |
| **SSO** | El usuario presenta su credencial una vez y entra en las demás aplicaciones del tenant. | [SSO entre aplicaciones](../guides/sso-multi-app.md) |
| **Autenticación M2M** | Tus sistemas piden un token para llamar a las APIs de EUDIStack, sin persona presente. | [Autenticación M2M](m2m.md) |

---

## Cómo encaja tu sistema

```mermaid
sequenceDiagram
    autonumber
    participant S as Tu aplicación o tu IdP
    participant V as Verifier de tu tenant
    participant W as Wallet del usuario

    S->>V: Redirige al login (OpenID Connect)
    W->>V: Presenta la credencial (OpenID4VP)
    V->>V: Comprueba la credencial
    V-->>S: Vuelve con el código
    S->>V: Canjea el código
    V-->>S: ID Token con los atributos verificados
```

- Tu sistema no habla nunca con el wallet. Integras un proveedor OIDC estándar.
- El **tenant** sale de la dirección: `https://<tenant>.stg.eudistack.net/verifier` en pruebas y `https://<tenant>.eudistack.net/verifier` en producción.
- El Verifier dice quién es la persona. Tu aplicación o tu IdP decide qué puede hacer.
- El Verifier también emite tokens para tus sistemas, sin persona presente: es la autenticación M2M.

---

## Elige tu camino

```mermaid
flowchart TD
    Q1{"¿Quién se autentica?"} -->|"Una persona"| Q2{"¿Tus aplicaciones ya usan<br/>un IdP propio?<br/>(Keycloak, Okta, Entra ID…)"}
    Q1 -->|"Un sistema, sin persona"| C["C. M2M<br/>con credencial de máquina"]
    Q2 -->|"No"| A["A. Login en tu aplicación<br/>tu aplicación es cliente OIDC del Verifier"]
    Q2 -->|"Sí"| B["B. Tu IdP como broker<br/>el Verifier es un proveedor externo de tu IdP"]
```

| Camino | Para quién | Qué haces |
|---|---|---|
| **[Login en tu aplicación](login-app.md)** | Una aplicación web, una SPA o una aplicación móvil sin IdP propio. | Tu aplicación es cliente OIDC del Verifier. Valida el ID Token y abre su propia sesión. |
| **[Tu IdP como broker](idp-broker.md)** | Una organización cuyas aplicaciones ya inician sesión con su IdP. | Registras el Verifier como proveedor de identidad externo en tu IdP. Vinculas cada login con la cuenta del usuario en tu IdP. Tus aplicaciones no cambian. |
| **[Autenticación M2M](m2m.md)** | Un sistema que llama a las APIs de EUDIStack sin persona presente. | Tu sistema pide un token al Verifier con su credencial de máquina y su clave privada. |

Si tienes un IdP propio, elige Tu IdP como broker. Tu IdP gobierna la sesión, los roles y la vinculación de cuentas en un solo punto.

---

## El alta como cliente

El login en tu aplicación y tu IdP como broker necesitan un alta como cliente. El alta no es autoservicio. La hace el equipo de EUDIStack para cada aplicación o IdP y cada entorno: primero en pruebas y, cuando termines, en producción. La autenticación M2M no necesita alta como cliente: ver [Autenticación M2M](m2m.md).

**1. Envía los datos.** [Contacta con soporte](../../support.md) con esta información:

| Dato | Ejemplo | Para qué sirve |
|---|---|---|
| Nombre de la aplicación | `Portal de proveedores` | El Verifier lo envía al wallet del usuario en la petición de la credencial. |
| Tipo de cliente | Confidencial | Con servidor o IdP: confidencial. Solo navegador o móvil: público. Ver [Tipos de cliente](login-app.md#tipos-de-cliente). |
| `redirect_uri` | `https://portal.empresa.example/oidc/callback` | Dirección exacta, con HTTPS, a la que vuelve el usuario con el código. Puedes dar varias. |
| `post_logout_redirect_uri` | `https://portal.empresa.example/` | A dónde vuelve el usuario tras el cierre de sesión. |
| URL de tus claves públicas (JWKS) | `https://portal.empresa.example/.well-known/jwks.json` | Solo para un cliente confidencial. El Verifier comprueba con ella la firma de tus `client_assertion`. |
| Credencial que pides | LEARCredentialEmployee | Define el scope de tu login. |
| Entorno | Pruebas | Pides el alta de producción aparte. |

**2. Recibe la respuesta.** El equipo te envía:

- Tu `client_id`. Cada entorno lo registra aparte: el alta de uno no sirve en el otro.
- La dirección del **discovery** de tu tenant: `https://<tenant>.stg.eudistack.net/verifier/.well-known/openid-configuration` en pruebas y `https://<tenant>.eudistack.net/verifier/.well-known/openid-configuration` en producción. De él salen todos los endpoints y las claves públicas del Verifier.

!!! info "Sin secretos compartidos"
    Un cliente confidencial se autentica con su propia clave privada (`private_key_jwt`, RFC 7523). La clave no sale nunca de tu servidor. El Verifier no reparte `client_secret`. Si cambias de clave, publícala en tu JWKS con un `kid` nuevo: no hace falta cambiar el alta.

---

## Qué credencial presenta el usuario

Los ejemplos de esta sección usan la **LEARCredentialEmployee**: la credencial de empleado que una organización emite a su personal. Lleva los datos de la persona (`mandatee`), los de su organización (`mandator`) y sus poderes (`power`). El flujo es el mismo con cualquier otra credencial: cambian el scope y los atributos. Ver [los atributos del ID Token](login-app.md#paso-3-lee-los-atributos).

---

## Tu recorrido

1. **[Elige tu camino](#elige-tu-camino)**: login en tu aplicación, tu IdP como broker o autenticación M2M.
2. **[Pide el alta](#el-alta-como-cliente)** en el entorno de pruebas. Para M2M, [prepara el acceso](../issuer/access.md).
3. **Integra** con la guía de tu camino: [Login en tu aplicación](login-app.md), [Tu IdP como broker](idp-broker.md) o [Autenticación M2M](m2m.md).
4. **Añade el SSO** si tienes varias aplicaciones: [SSO entre aplicaciones](../guides/sso-multi-app.md).
5. **Ve a producción** con la [referencia de la API](../api-reference/verifier.md) y [el alta de producción](login-app.md#del-entorno-de-pruebas-a-produccion).

!!! info "Lo que describen estas páginas"
    Estas páginas describen lo que funciona hoy en el entorno de pruebas (`stg`). Cuando algo está definido pero aún no desplegado, la guía lo dice de forma explícita.
