# Referencia de la API del Emisor

APIs del emisor de EUDIStack para los sistemas que se integran con él: emitir atestaciones, consultar lo emitido, revocarlo y comprobar su estado. Esta página publica el contrato de cada API, el mismo para todos los clientes. Cómo usarlas paso a paso está en [Integrar con el Emisor](../issuer/index.md).

[:material-book-open-variant: **Integrar con el Emisor**](../issuer/index.md){ .md-button .md-button--primary }
[:material-key: Autenticación M2M](../issuer/authentication.md){ .md-button }

## Antes de empezar

| | |
|---|---|
| Dirección base | `https://<tenant>.eudistack.net/issuer` en producción y `https://<tenant>.stg.eudistack.net/issuer` en pruebas, por ejemplo `https://sandbox.stg.eudistack.net/issuer`. Las rutas de los contratos son relativas a ella. |
| Autenticación | `Authorization: Bearer <access_token>`. El token lo emite el Verifier de tu tenant a tu sistema, autenticado con su credencial de máquina (ver [Autenticación M2M](../issuer/authentication.md)). Las listas de estado no requieren autenticación. |
| Tenant | Se deduce de la dirección. No envíes cabecera de tenant. |
| Autorización | La deciden los poderes de la credencial con la que te autenticas. |
| Errores | `application/problem+json` (RFC 9457). `type` es un código estable; cada respuesta del contrato enumera los suyos. |

## Estado de cada API

| API | Para qué sirve | Estado |
|---|---|---|
| [Emisión](#api-de-emision) | Emitir una atestación y renovar su oferta mientras está en borrador. | Disponible. `direct` con tipos ligados al wallet del titular: próximamente. |
| [Consulta](#api-de-consulta) | Listar lo emitido, buscar por la persona y ver el detalle de una emisión. | Disponible. |
| [Revocación](#api-de-revocacion) | Revocar una atestación válida. | Disponible. |
| [Catálogo](#api-del-catalogo) | Consultar los tipos que emite tu tenant, su configuración y sus identificadores de búsqueda. | Disponible, solo lectura. |
| [Listas de estado](#listas-de-estado) | Publicar el estado de revocación para los verificadores. | Disponible. |

Los contratos describen lo que está desplegado en el entorno `stg`.

---

## API de emisión

[:material-book-open-variant: Guía: Emitir y entregar](../guides/issuance-api.md){ .md-button }
[:material-download: Descargar OpenAPI](openapi/issuer-issuance.yaml){ .md-button download="issuer-issuance.yaml" }

<swagger-ui src="openapi/issuer-issuance.yaml"/>

---

## API de consulta

[:material-book-open-variant: Guía: Consultar](../guides/query-api.md){ .md-button }
[:material-download: Descargar OpenAPI](openapi/issuer-query.yaml){ .md-button download="issuer-query.yaml" }

<swagger-ui src="openapi/issuer-query.yaml"/>

---

## API de revocación

[:material-book-open-variant: Guía: Revocar](../guides/revocation-api.md){ .md-button }
[:material-download: Descargar OpenAPI](openapi/issuer-revocation.yaml){ .md-button download="issuer-revocation.yaml" }

<swagger-ui src="openapi/issuer-revocation.yaml"/>

---

## API del catálogo

[:material-book-open-variant: Guía: Qué identificadores tiene tu tenant](../guides/query-api.md#que-identificadores-tiene-tu-tenant){ .md-button }
[:material-download: Descargar OpenAPI](openapi/issuer-catalog.yaml){ .md-button download="issuer-catalog.yaml" }

<swagger-ui src="openapi/issuer-catalog.yaml"/>

---

## Listas de estado

[:material-download: Descargar OpenAPI](openapi/issuer-status-lists.yaml){ .md-button download="issuer-status-lists.yaml" }

<swagger-ui src="openapi/issuer-status-lists.yaml"/>

---

## Endpoints OID4VCI

Los endpoints que usa el wallet para recoger la atestación (oferta, autorización, token, nonce, credencial y notificación) siguen [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html). Un sistema integrador no los llama. Las direcciones exactas de cada tenant se publican en los metadatos del emisor:

```text
https://<tenant>.eudistack.net/.well-known/openid-credential-issuer/issuer
```
