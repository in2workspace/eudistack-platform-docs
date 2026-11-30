# API de consulta

Consulta desde tu backend lo que ha emitido tu organización: el detalle de una emisión por su identificador y el listado de lo emitido. Sin pasar por el Portal de Administración.

[:material-file-document: **Contrato OpenAPI de consulta**](../api-reference/issuer.md#api-de-consulta){ .md-button .md-button--primary }
[:material-cog-transfer: API de emisión](issuance-api.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Necesitas saber en qué estado está una atestación que emitiste, por ejemplo antes de revocarla.
    - Quieres alimentar tus propios sistemas con lo emitido.

??? info "Requisitos previos"
    - Un `access_token` del Verifier, obtenido con la credencial de máquina de tu sistema, como en el [paso 1 de la API de emisión](issuance-api.md#paso-1-obten-el-token-de-acceso).
    - El poder `Onboarding · Execute` en el dominio de tu tenant. Ves los procesos de emisión de tu organización; el administrador del tenant ve los de todo el tenant.

Esta guía describe lo que la API hace hoy. Lo que llegará en próximas versiones está al final, en [Próximas versiones](#proximas-versiones).

---

## Detalle de una emisión

`GET /issuer/api/v1/issuances/{id}`

`{id}` es el identificador del proceso de emisión: el que devuelve la emisión en la cabecera `Location`, o el `procedure_id` del listado.

```http
GET /issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90 HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

```json
{
  "procedure_id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
  "credential_configuration_id": "learcredential.employee.w3c.4",
  "lifeCycleStatus": "VALID",
  "email": "maria.garcia@empresa.example",
  "credential": { "...": "datos de la atestación" }
}
```

| Campo | Descripción |
|---|---|
| `procedure_id` | Identificador del proceso de emisión. |
| `credential_configuration_id` | Tipo de atestación. |
| `lifeCycleStatus` | Estado del proceso. Ver [Estados](#estados-de-un-proceso-de-emision). |
| `email` | Correo del titular, o de la persona responsable en una atestación de máquina. |
| `credential` | Datos de la atestación, incluidas sus fechas de vigencia. |

Cada acceso al detalle queda registrado, porque devuelve datos personales. Pídelo solo cuando necesites los datos de la atestación.

Un proceso que no existe y uno que está fuera de tu ámbito reciben la misma respuesta: 404 `issuance_not_found`.

### Estados de un proceso de emisión

| Estado | Significado |
|---|---|
| `DRAFT` | Emisión creada; el titular aún no ha recogido la atestación. |
| `WITHDRAWN` | Emisión retirada antes de que el titular la recogiera. |
| `ISSUED` | Atestación entregada con una fecha de inicio de vigencia futura. |
| `VALID` | Atestación vigente. Es la única que se puede revocar. |
| `REVOKED` | Atestación revocada. Es definitivo. |
| `EXPIRED` | Atestación caducada. |
| `ARCHIVED` | Proceso terminado y archivado. |

---

## Listar lo emitido

`GET /issuer/api/v1/issuances`

Devuelve **todos** los procesos de emisión de tu ámbito en una sola respuesta, del cambio más reciente al más antiguo y en todos los estados. El listado no incluye los datos de la atestación: para verlos, pide el detalle.

!!! warning "Sin filtros ni paginación"
    El listado no admite parámetros. Si envías alguno, por ejemplo `limit`, `status` o un identificador de la persona, se ignora y recibes igualmente todo tu ámbito. No trates esa respuesta como un resultado filtrado. Para un proceso concreto, pide su detalle con el identificador que guardaste al emitir.

```json
{
  "credential_procedures": [
    {
      "credential_procedure": {
        "procedure_id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
        "organization_identifier": "VATES-B00000000",
        "credential_type": "learcredential.employee.w3c.4",
        "status": "VALID",
        "subject": "María García López",
        "created_at": "2026-10-01T09:10:02Z",
        "expires_at": "2027-10-01T09:12:44Z",
        "updated": "2026-10-01T09:12:44Z"
      }
    }
  ]
}
```

| Campo | Descripción |
|---|---|
| `procedure_id` | Identificador del proceso de emisión. |
| `organization_identifier` | Organización a la que pertenece el proceso. |
| `credential_type` | Tipo de atestación. |
| `status` | Estado del proceso. Mismos valores que `lifeCycleStatus` en el detalle. |
| `subject` | Nombre del titular. |
| `created_at` | Fecha de creación del proceso. |
| `expires_at` | Fin de la vigencia de la atestación. |
| `updated` | Fecha del último cambio del proceso. |

---

## Errores

Los errores se devuelven como `application/problem+json` (RFC 9457). Programa tu lógica sobre `type`, no sobre `title` ni `detail`.

| HTTP | `type` | Causa | Qué hacer |
|---|---|---|---|
| 400 | `BAD_REQUEST` | `{id}` no es un UUID. | Corrige el identificador. |
| 401 | `invalid_token`, `authentication_error` | Falta el token, no es válido o ha caducado. | Pide un token nuevo. |
| 403 | `insufficient_permission` | Los poderes de tu credencial no permiten consultar. | Revisa los poderes de la credencial de máquina. |
| 404 | `issuance_not_found` | El proceso no existe o está fuera de tu ámbito. | Revisa el identificador. |
| 429 | `rate_limited` | Se ha superado el límite de volumen: 300 peticiones por minuto y organización para sistemas. | Espera lo que indique `Retry-After`. |
| 500 | `INTERNAL_SERVER_ERROR` | Error interno. | Reintenta más tarde. |

??? warning "Consideraciones de seguridad"
    - El detalle devuelve datos personales del titular. Pídelo solo cuando los necesites y no los guardes más tiempo del necesario.
    - No pongas datos personales en la URL, como un DNI o un correo: quedan en los registros de los servidores y los proxies intermedios.

---

## Próximas versiones

Estas funciones están definidas pero aún no desplegadas. No construyas sobre ellas hasta que esta guía las describa como disponibles:

- **Filtros y paginación del listado**: por estado del ciclo de vida (`life_cycle_status`) y por tipo de atestación, con `limit` y `cursor`.
- **Búsqueda por un identificador de la persona**, como el DNI o el número de colegiado, y **búsqueda por nombre**. Será una petición `POST` con el identificador en el **cuerpo**, nunca en la URL.
- **Más campos** en el listado y en el detalle.

---

## Referencia completa

El contrato de la API de consulta, con sus campos, respuestas y códigos de error, está en la [referencia de la API del Issuer](../api-reference/issuer.md#api-de-consulta).
