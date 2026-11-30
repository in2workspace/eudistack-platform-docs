# API de consulta

Consulta desde tu backend lo que ha emitido tu organización: el detalle de una emisión por su identificador y el listado de lo emitido. Sin pasar por el Portal de Administración.

[:material-file-document: **Contrato OpenAPI de consulta**](../api-reference/issuer.md#api-de-consulta){ .md-button .md-button--primary }
[:material-cog-transfer: API de emisión](issuance-api.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Necesitas saber en qué estado está una atestación que emitiste, por ejemplo antes de revocarla.
    - Quieres alimentar tus propios sistemas con lo emitido.

??? info "Requisitos previos"
    - Un `access_token` del Verifier, obtenido con tu credencial de máquina. Ver [Autenticación M2M](../issuer/authentication.md).
    - El poder `Onboarding · Execute` de tu tenant. Con el poder de organización ves los procesos de tu organización; con el de tenant, los de todo el tenant. Ver [el poder de tu credencial](../issuer/access.md#el-poder-de-tu-credencial).

Esta guía describe lo que la API hace hoy. Al final, en [Próxima versión](#proxima-version), está cómo será.

!!! warning "La forma de la respuesta va a cambiar"
    En la próxima versión, el listado y el detalle cambian el nombre de varios campos, por ejemplo `procedure_id` pasa a `id` y `lifeCycleStatus` a `life_cycle_status`. Es un cambio incompatible. Si programas hoy contra esta API, lee la respuesta en un solo punto de tu código. Así la adaptas con poco esfuerzo. Ver [Próxima versión](#proxima-version).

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
    El listado no admite parámetros. Si envías alguno, por ejemplo `limit`, `status` o un identificador de la persona, la API lo ignora. Recibes igualmente todo tu ámbito. No trates esa respuesta como un resultado filtrado. Para un proceso concreto, pide su detalle con el identificador que guardaste al emitir.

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

## Próxima versión

Esto es lo que está definido para la próxima versión de la API. Aún no está desplegado: no lo uses hasta que esta guía lo describa como disponible.

### Listado con filtros y paginación

`GET /issuer/api/v1/issuances?life_cycle_status=VALID,REVOKED&credential_configuration_id=learcredential.employee.w3c.4&limit=50`

| Parámetro | Descripción |
|---|---|
| `life_cycle_status` | Uno o varios estados, separados por comas. |
| `credential_configuration_id` | Solo un tipo de atestación. |
| `limit` | Resultados por página, de 1 a 200. Por defecto, 50. |
| `cursor` | Valor de `next_cursor` de la página anterior. |

Para recorrer todo el listado, repite la petición con `cursor` igual al `next_cursor` recibido hasta que valga `null`.

### Búsqueda por la persona

`POST /issuer/api/v1/issuances/search`

El dato de la persona va en el **cuerpo**, nunca en la URL. Una petición lleva un identificador o un nombre, nunca los dos:

=== "Por identificador"

    ```json
    { "identifier_type": "dni", "identifier": "12345678Z", "life_cycle_status": ["VALID"] }
    ```

    `identifier_type` es un **identificador de búsqueda** que declara el catálogo de tu tenant para un tipo, por ejemplo `dni` o `colegiado`. La coincidencia es exacta. EUDIStack no guarda el valor en claro: compara una huella del valor.

=== "Por nombre"

    ```json
    { "subject": "garcia" }
    ```

    Busca el texto en el nombre del titular, sin distinguir mayúsculas ni acentos. Mínimo 3 caracteres.

La búsqueda admite los mismos filtros y la misma paginación que el listado. Tiene un límite de volumen más bajo, porque busca datos personales.

### Nueva forma de la respuesta

El listado y la búsqueda devuelven `issuances` y `next_cursor`. El detalle devuelve los mismos campos que el listado y, además, `credential`:

```json
{
  "issuances": [
    {
      "id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
      "organization_identifier": "VATES-B12345678",
      "credential_configuration_id": "learcredential.employee.w3c.4",
      "credential_format": "jwt_vc_json",
      "life_cycle_status": "VALID",
      "subject": "María García López",
      "email": "maria.garcia@empresa.example",
      "delivery": "email",
      "valid_from": "2026-10-01T09:12:44Z",
      "valid_until": "2027-10-01T09:12:44Z",
      "created": "2026-10-01T09:10:02Z",
      "created_by": "sistema-rrhh@empresa.example",
      "updated": "2026-10-01T09:12:44Z"
    }
  ],
  "next_cursor": null
}
```

| Hoy | Próxima versión |
|---|---|
| `credential_procedures[].credential_procedure` | `issuances[]` |
| `procedure_id` | `id` |
| `credential_type` (listado) | `credential_configuration_id` |
| `status` (listado), `lifeCycleStatus` (detalle) | `life_cycle_status` |
| `created_at` | `created` |
| `expires_at` | `valid_until` |
| — | `next_cursor`, `credential_format`, `email`, `delivery`, `valid_from`, `created_by` |

`updated` pasa a ser la fecha de creación o del último cambio de estado.

---

## Referencia completa

El contrato de la API de consulta, con sus campos, respuestas y códigos de error, está en la [referencia de la API del Issuer](../api-reference/issuer.md#api-de-consulta).
