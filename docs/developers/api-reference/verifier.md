# Verifier API

El Verifier es un proveedor OpenID Connect. Su contrato es el de OpenID Connect y OAuth 2.0: no tiene una API propia para integradores. Todos sus endpoints salen del documento de discovery de tu tenant.

```text
https://<tenant>.stg.eudistack.net/verifier/.well-known/openid-configuration   (pruebas)
https://<tenant>.eudistack.net/verifier/.well-known/openid-configuration       (producción)
```

[:material-book-open-variant: Integrar con el Verificador](../verifier/index.md){ .md-button }

---

## Endpoints que usas

| Endpoint | Ruta | Para qué | Guía |
|---|---|---|---|
| Discovery | `/verifier/.well-known/openid-configuration` | Endpoints, claves y capacidades del Verifier. | Todas |
| `authorization_endpoint` | `/verifier/oidc/authorize` | Inicia el login con credencial. | [A](../verifier/login-app.md), [B](../verifier/idp-broker.md) |
| `token_endpoint` | `/verifier/oidc/token` | Canjea el código, renueva con el Refresh Token y emite tokens M2M. | [A](../verifier/login-app.md), [B](../verifier/idp-broker.md), [C](../verifier/m2m.md) |
| `jwks_uri` | `/verifier/oidc/jwks` | Claves públicas para validar los tokens. EC P-256, `ES256`. | [A](../verifier/login-app.md) |
| `end_session_endpoint` | `/verifier/oidc/logout` | Cierra la sesión (OpenID Connect RP-Initiated Logout). Exige `id_token_hint`. | [A](../verifier/login-app.md) |

El discovery publica también `userinfo_endpoint`, `revocation_endpoint`, `introspection_endpoint` y `device_authorization_endpoint`. No están documentados para la integración: no dependas de ellos. Lee los atributos del ID Token.

---

## Grants del `token_endpoint`

| `grant_type` | Para qué | Autenticación del cliente |
|---|---|---|
| `authorization_code` | Canjear el código del login. | `private_key_jwt` (cliente confidencial) o ninguna (cliente público). Siempre con PKCE `S256`. |
| `refresh_token` | Renovar la sesión. | La misma que en el canje. |
| `client_credentials` | Token de un sistema (M2M). | `private_key_jwt` con la presentación de la credencial de máquina en `vp_token`. Sin alta como cliente. |

---

## Tokens

| Token | Formato | Duración |
|---|---|---|
| ID Token | JWT firmado en `ES256` | 60 segundos |
| Access Token | JWT firmado en `ES256` | 15 minutos (`expires_in: 899`) |
| Refresh Token | Opaco, de un solo uso | 12 horas |

El discovery anuncia `RS256` en `id_token_signing_alg_values_supported`, pero el Verifier firma en `ES256`. Configura `ES256` en tu librería.

Los atributos del ID Token con la LEARCredentialEmployee están en [Leer los atributos](../verifier/login-app.md#paso-3-leer-los-atributos).

---

## Errores

El `token_endpoint` responde con los errores de OAuth 2.0 (RFC 6749 §5.2) en JSON: `{"error": "invalid_grant"}`, `{"error": "invalid_client"}`… Los errores del login vuelven a tu `redirect_uri` con `error` y `state`, salvo cuando el `client_id` o la `redirect_uri` no son válidos: entonces el Verifier muestra su página de error.

Los casos frecuentes y qué hacer están en cada guía:

- [Errores del login](../verifier/login-app.md#errores-frecuentes)
- [Errores de M2M](../verifier/m2m.md#errores-frecuentes)
