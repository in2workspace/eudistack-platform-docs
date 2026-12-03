# Consultar

Consulta desde tu backend lo que ha emitido tu organización, sin pasar por el Portal de Administración. La API tiene tres operaciones: el listado, la búsqueda por la persona y el detalle de una emisión.

[:material-file-document: **Contrato OpenAPI de consulta**](../api-reference/issuer.md#api-de-consulta){ .md-button .md-button--primary }
[:material-cog-transfer: Emitir y entregar](issuance-api.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Necesitas saber en qué estado está una atestación que emitiste, por ejemplo antes de revocarla.
    - Necesitas encontrar las atestaciones de una persona.
    - Quieres alimentar tus propios sistemas con lo emitido.

??? info "Requisitos previos"
    - Un `access_token` del Verifier, obtenido con tu credencial de máquina. Ver [Autenticación M2M](../issuer/authentication.md).
    - El poder `Onboarding · Execute` de tu tenant. Con el poder de organización ves los procesos de tu organización; con el de tenant, los de todo el tenant. Ver [el poder de tu credencial](../issuer/access.md#el-poder-de-tu-credencial).

!!! abstract "En resumen"
    1. **[Lista lo emitido](#listar-lo-emitido)** por páginas, con filtros por estado y por tipo.
    2. **[Busca por la persona](#buscar-por-la-persona)** con su nombre o con un identificador, en el cuerpo de la petición.
    3. **[Pide el detalle](#detalle-de-una-emision)** solo cuando necesites los datos de la atestación.

---

## Listar lo emitido

`GET /issuer/api/v1/issuances`

Devuelve los procesos de emisión de tu ámbito por páginas, del cambio más reciente al más antiguo. Un cambio es la creación del proceso o un cambio de estado. El listado no incluye los datos de la atestación: para verlos, pide el [detalle](#detalle-de-una-emision).

```http
GET /issuer/api/v1/issuances?life_cycle_status=VALID,REVOKED&credential_configuration_id=learcredential.employee.w3c.4&limit=50 HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

| Parámetro | Descripción |
|---|---|
| `life_cycle_status` | Uno o varios [estados](#estados-de-un-proceso-de-emision), separados por comas. Sin él, recibes todos los estados. |
| `credential_configuration_id` | Solo un tipo de atestación. |
| `limit` | Resultados por página, de 1 a 200. Por defecto, 50. |
| `cursor` | Valor de `next_cursor` de la página anterior. |

Los filtros se pueden combinar. La API ignora los parámetros que no conoce.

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
      "created_by": "anonymous",
      "updated": "2026-10-01T09:12:44Z"
    }
  ],
  "next_cursor": "eyJ0IjoiMjAyNi0xMC0wMVQwOToxMjo0NFoi..."
}
```

| Campo | Descripción |
|---|---|
| `id` | Identificador del proceso de emisión. Es el mismo que devuelve la emisión en `Location`. |
| `organization_identifier` | Organización a la que pertenece el proceso. |
| `credential_configuration_id` | Tipo de atestación. |
| `credential_format` | Formato de la atestación, por ejemplo `jwt_vc_json` o `dc+sd-jwt`. |
| `life_cycle_status` | Estado del proceso. Ver [Estados](#estados-de-un-proceso-de-emision). |
| `subject` | Titular, máquina u objeto al que se refiere la atestación. |
| `email` | Correo del titular, o de la persona responsable en una atestación de máquina. |
| `delivery` | Modo de entrega: `email`, `ui` o `direct`. |
| `valid_from`, `valid_until` | Inicio y fin de la vigencia de la atestación. |
| `created` | Fecha de creación del proceso. |
| `created_by` | Quién pidió la emisión. Hoy vale casi siempre `anonymous`: no lo uses para identificar a quien emitió. |
| `updated` | Fecha del último cambio: la creación o el último cambio de estado. |

### Recorrer todas las páginas

1. Pide la primera página sin `cursor`.
2. Si `next_cursor` no es `null`, pide la página siguiente con `cursor` igual a ese valor.
3. Repite el paso 2 hasta que `next_cursor` sea `null`.

Envía los mismos filtros en todas las páginas. Si cambias un filtro con un cursor, la API responde 400 `invalid_request`. El cursor es opaco: no lo construyas ni lo modifiques.

---

## Buscar por la persona

`POST /issuer/api/v1/issuances/search`

Busca los procesos de una persona. El dato de la persona va en el **cuerpo**, nunca en la URL. Una petición lleva un nombre o un identificador, nunca los dos.

=== "Por nombre"

    ```json
    { "subject": "garcia", "life_cycle_status": ["VALID"] }
    ```

    Busca el texto dentro de `subject`, sin distinguir mayúsculas ni acentos. El texto debe tener al menos 3 caracteres sin contar los espacios.

=== "Por identificador"

    ```json
    { "identifier_type": "dni", "identifier": "12345678Z", "life_cycle_status": ["VALID"] }
    ```

    `identifier_type` es un **identificador de búsqueda** que declara el catálogo de tu tenant para un tipo, por ejemplo `dni` o `colegiado`. Sus valores no son fijos: cada tenant elige los suyos. Para saber cuáles tiene el tuyo, ver [Qué identificadores tiene tu tenant](#que-identificadores-tiene-tu-tenant). La coincidencia es exacta. EUDIStack no guarda el valor en claro: compara una huella del valor. Si ningún tipo de tu tenant declara ese identificador, la API responde 400 `unknown_identifier_type`.

La búsqueda admite los mismos filtros y la misma paginación que el listado, como campos del cuerpo. `life_cycle_status` es una lista. La respuesta tiene la misma forma que el listado. La API rechaza los campos que no conoce.

La búsqueda tiene un límite de volumen más bajo que el listado, porque busca datos personales. Ver [Errores](#errores).

### Qué identificadores tiene tu tenant

Los identificadores de búsqueda están en el catálogo de tu tenant, en `search_identifiers` de cada tipo. Consúltalo con el mismo token que usas para buscar:

```http
GET /issuer/api/v1/attestation-catalog HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

```json
[
  {
    "credential_configuration_id": "learcredential.employee.w3c.4",
    "enabled": true,
    "search_identifiers": [
      { "name": "organization_identifier", "field": ["credentialSubject", "mandate", "mandator", "organizationIdentifier"] }
    ],
    "...": "el resto de la configuración del tipo"
  }
]
```

- `name` es el valor que envías en `identifier_type`.
- `field` es el dato de la atestación que se compara con `identifier`.
- El `name` es una etiqueta del catálogo, no un campo de la respuesta. En el ejemplo, `organization_identifier` busca por la organización del mandator de la credencial. No es el campo `organization_identifier` del listado, que es la organización a la que pertenece el proceso.
- Un tipo sin identificadores tiene `search_identifiers` vacío: solo se puede buscar por nombre.
- Cada identificador vale solo para su tipo. Si buscas atestaciones de varios tipos, cada tipo tiene que declarar un identificador con el mismo `name`.

Los identificadores los configura quien administra el tenant. Si necesitas buscar por un dato que no aparece, pídelo a tu interlocutor de EUDIStack. Cuando se añade un identificador, EUDIStack lo calcula también para lo ya emitido, en unos minutos. El contrato completo está en la [referencia de la API del catálogo](../api-reference/issuer.md#api-del-catalogo).

---

## Detalle de una emisión

`GET /issuer/api/v1/issuances/{id}`

`{id}` es el identificador del proceso de emisión: el que devuelve la emisión en la cabecera `Location`, o el `id` del listado.

```http
GET /issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90 HTTP/1.1
Host: sandbox.stg.eudistack.net
Authorization: Bearer <access_token>
```

El detalle devuelve los mismos campos que el listado y, además, `credential`: los datos de la atestación.

```json
{
  "id": "0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90",
  "credential_configuration_id": "learcredential.employee.w3c.4",
  "life_cycle_status": "VALID",
  "...": "los demás campos del listado",
  "credential": { "...": "datos de la atestación" }
}
```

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

## Errores

Los errores se devuelven como `application/problem+json` (RFC 9457). Programa tu lógica sobre `type`, no sobre `title` ni `detail`. En los errores 400, `violations` indica cada campo incorrecto.

| HTTP | `type` | Causa | Qué hacer |
|---|---|---|---|
| 400 | `invalid_request` | Un parámetro o un campo no es válido. Por ejemplo: `limit` fuera de 1 a 200, un estado desconocido, un cursor no válido o de otros filtros, `{id}` que no es un UUID, o una búsqueda sin criterio o con los dos. | Corrige lo que indica `violations`. |
| 400 | `unknown_identifier_type` | Ningún tipo de tu tenant declara ese identificador de búsqueda. | Usa un identificador del catálogo de tu tenant, o busca por nombre. |
| 401 | `invalid_token`, `authentication_error` | Falta el token, no es válido o ha caducado. | Pide un token nuevo. |
| 403 | `insufficient_permission` | Los poderes de tu credencial no permiten consultar. | Revisa los poderes de la credencial de máquina. |
| 404 | `issuance_not_found` | El proceso no existe o está fuera de tu ámbito. | Revisa el identificador. |
| 429 | `rate_limited` | Se ha superado el límite de volumen. Para sistemas: 300 peticiones por minuto y organización en el listado y el detalle, 60 en la búsqueda. | Espera lo que indique `Retry-After`. |
| 500 | `internal_error` | Error interno. | Reintenta más tarde. |

??? warning "Consideraciones de seguridad"
    - El detalle devuelve datos personales del titular. Pídelo solo cuando los necesites y no los guardes más tiempo del necesario.
    - No pongas datos personales en la URL, como un DNI o un correo: quedan en los registros de los servidores y los proxies intermedios. Para buscar por la persona, usa `POST /search`.

---

## Siguientes pasos

- Revoca una atestación con el identificador del proceso: [Revocar](revocation-api.md).
- Consulta todos los campos, respuestas y códigos de error en el [contrato de la API de consulta](../api-reference/issuer.md#api-de-consulta).
