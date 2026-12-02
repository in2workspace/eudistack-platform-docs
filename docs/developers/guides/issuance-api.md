# Emitir y entregar

Emite atestaciones desde tu backend con una sola llamada y elige cómo se entregan al titular: por correo, como oferta en tu aplicación o firmadas en la respuesta.

[:material-file-document: **Contrato OpenAPI de emisión**](../api-reference/issuer.md#api-de-emision){ .md-button .md-button--primary }
[:material-rocket-launch: Inicio rápido](../issuer/quickstart.md){ .md-button }

??? tip "¿Cuándo usar esta guía?"
    - Tu sistema ya sabe **cuándo** debe emitir una atestación: alta de un empleado, colegiación, fin de un curso.
    - Quieres emitir desde tus propios procesos, sin que una persona entre al Portal de Emisión o al Portal de Administración.
    - Necesitas reintentar de forma segura, sin emitir dos veces la misma atestación.

??? info "Requisitos previos"
    - Un `access_token` del Verifier, obtenido con tu credencial de máquina. Ver [Autenticación M2M](../issuer/authentication.md).
    - El `credential_configuration_id` de cada tipo que vas a emitir, habilitado en tu tenant, y los datos de su `payload`. Ver el [Catálogo de tipos](../issuer/catalog.md).

!!! abstract "En resumen"
    1. **[Elige el modo de entrega](#paso-1-elige-el-modo-de-entrega)**: `email`, `ui` o `direct`.
    2. **[Pide la emisión](#paso-2-pide-la-emision)** con una clave de idempotencia nueva.
    3. **Guarda el identificador** de la cabecera `Location`. Con él consultas, renuevas la oferta y revocas.
    4. **[Comprueba cuándo el titular la recoge](#saber-cuando-el-titular-recoge-la-atestacion)** con la API de consulta.

---

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant App as Tu sistema
    participant V as Verifier
    participant I as API de emisión

    App->>V: POST /verifier/oidc/token (client_credentials)
    V-->>App: access_token
    App->>I: POST /issuer/api/v1/issuances<br/>Bearer + X-Idempotency-Key
    I->>I: Comprueba poderes, tipo y datos
    alt delivery = email
        I-->>App: 200 · oferta enviada al correo del titular
    else delivery = ui
        I-->>App: 200 · credential_offer_uri
    else delivery = direct
        I-->>App: 200 · atestación firmada
    end
    Note over App,I: Location: identificador del proceso de emisión
```

Cada petición emite **una** atestación para **un** titular, con **un** modo de entrega. La respuesta incluye la cabecera `Location` con el identificador del proceso: es la referencia para consultarlo, renovar la oferta o revocarlo después.

---

## Paso 1: Elige el modo de entrega

El campo `delivery` decide qué hace EUDIStack con la atestación y qué te devuelve la API. Admite un solo valor.

| `delivery` | Qué hace EUDIStack | Qué devuelve la API | Cuándo usarlo |
|---|---|---|---|
| `email` (por defecto) | Envía al titular un correo con la oferta de la atestación. | La confirmación del envío. | El titular guarda la atestación en su wallet desde el correo. |
| `ui` | Prepara la oferta y te la devuelve. | `credential_offer_uri`. | Tu aplicación muestra la oferta al titular, por ejemplo como código QR. |
| `direct` | Firma la atestación y te la devuelve, sin wallet de por medio. | `signed_credential`. | El titular es una máquina o un producto. |

Con `email` y `ui`, el campo opcional `grant_type` decide cómo recoge el titular la atestación en su wallet: `authorization_code` (por defecto) o `urn:ietf:params:oauth:grant-type:pre-authorized_code`.

No todos los tipos admiten todos los modos. El [catálogo](../issuer/catalog.md) dice cuáles admite cada uno.

### Abrir la oferta en un wallet concreto

Con `ui`, la API devuelve el `credential_offer_uri` con el esquema `openid-credential-offer://`. El dispositivo del titular lo abre con el wallet que tenga registrado para ese esquema. Si no tiene ninguno, el enlace no hace nada. Para abrir la oferta en un wallet concreto, por ejemplo el wallet web de EUDIStack, cambia el principio del enlace. Pon la dirección donde ese wallet recibe ofertas y deja el resto igual:

| | Enlace |
|---|---|
| Devuelve la API | `openid-credential-offer://?credential_offer_uri=https%3A%2F%2Fsandbox.stg.eudistack.net%2Fissuer%2Foid4vci%2Fv1%2Fcredential-offer%2FpV7DBgfDTXWGfq0mBPMg8Q` |
| Muestras al titular | `https://sandbox.stg.eudistack.net/wallet/protocol/callback?credential_offer_uri=https%3A%2F%2Fsandbox.stg.eudistack.net%2Fissuer%2Foid4vci%2Fv1%2Fcredential-offer%2FpV7DBgfDTXWGfq0mBPMg8Q` |

- Sustituye solo `openid-credential-offer://`. La consulta `?credential_offer_uri=…` se conserva tal cual: ya viene codificada y no hay que volver a codificarla.
- Si construyes el enlace a partir del valor de `credential_offer_uri` ya decodificado, codifícalo una sola vez.
- El wallet web de EUDIStack recibe ofertas en `https://<tenant>.eudistack.net/wallet/protocol/callback`. Si el titular no ha iniciado sesión en el wallet, se le pide antes de mostrar la oferta.
- Para otro wallet, usa la dirección que documente ese wallet para recibir ofertas. OID4VCI 1.0 la llama `credential_offer_endpoint` y prevé que el wallet la publique en sus metadatos.
- El resultado es un enlace `https` normal: sirve como código QR, como botón o en un correo, y abre el wallet web aunque el titular no tenga ninguna app instalada.

=== "JavaScript"

    ```javascript
    const WALLET_OFFER_ENDPOINT = "https://sandbox.stg.eudistack.net/wallet/protocol/callback";

    function toWalletLink(credentialOfferUri) {
      const query = credentialOfferUri.substring(credentialOfferUri.indexOf("?"));
      return WALLET_OFFER_ENDPOINT + query;
    }
    ```

=== "Java"

    ```java
    static final String WALLET_OFFER_ENDPOINT = "https://sandbox.stg.eudistack.net/wallet/protocol/callback";

    static String toWalletLink(String credentialOfferUri) {
        String query = credentialOfferUri.substring(credentialOfferUri.indexOf('?'));
        return WALLET_OFFER_ENDPOINT + query;
    }
    ```

Si [renuevas la oferta](#renovar-la-oferta), aplica la misma transformación al enlace nuevo.

### La clave del titular (`holder_key`)

Algunos tipos quedan ligados a una clave del titular:

- **Tipos de persona**, como el empleado: el wallet aporta la clave al recoger la atestación. No envíes `holder_key`. Estos tipos no admiten `direct`.
- **Tipos de máquina** (`learcredential.machine.*`): envía siempre la **clave pública** de la máquina en `holder_key`, en formato JWK (RFC 7517), sea cual sea el modo. Una máquina no tiene wallet que aporte su clave.

EUDIStack no pide prueba de que el titular controla la clave de `holder_key`. Si la clave incluye la parte privada (`d`), la API responde `invalid_holder_key`.

---

## Paso 2: Pide la emisión

`POST /issuer/api/v1/issuances`

| Campo | Obligatorio | Descripción |
|---|---|---|
| `credential_configuration_id` | Sí | Tipo de atestación, habilitado en tu tenant. |
| `payload` | Sí | Datos de la atestación. Ver el [catálogo](../issuer/catalog.md). |
| `email` | Sí | Correo del titular, o de la persona responsable en una atestación de máquina. |
| `delivery` | No | `email` (por defecto), `ui` o `direct`. |
| `grant_type` | No | Solo con `email` y `ui`. Ver el paso 1. |
| `holder_key` | Según el tipo | Clave pública del titular en JWK. Obligatoria en los tipos de máquina. |
| `organization` | No | `organizationIdentifier` de otra organización de tu tenant a la que pertenecerá la atestación. Solo con el poder de tenant (`type: organization`, ver [el poder de tu credencial](../issuer/access.md#el-poder-de-tu-credencial)); con el de organización, `403 insufficient_permission`. Por defecto, la organización de tu sistema. |

Dentro de `payload` puedes indicar `validFrom` y `validUntil` (ISO 8601) si el catálogo de tu tenant permite fijar la vigencia de ese tipo. Si no lo permite, EUDIStack ignora las fechas y aplica la vigencia por defecto del tipo.

=== "email"

    ```http
    POST /issuer/api/v1/issuances HTTP/1.1
    Host: sandbox.stg.eudistack.net
    Authorization: Bearer <access_token>
    X-Idempotency-Key: 7d1c9f3a-2b4e-4c8a-9f10-5e6d7a8b9c01
    Content-Type: application/json

    {
      "credential_configuration_id": "learcredential.employee.w3c.4",
      "delivery": "email",
      "email": "titular@empresa.example",
      "payload": { "...": "datos según el catálogo" }
    }
    ```

    ```http
    HTTP/1.1 200 OK
    Location: https://sandbox.stg.eudistack.net/issuer/api/v1/issuances/0b6f1d2e-8c4a-4b1f-9e2d-7a5c3f8e1b90
    Content-Type: application/json

    { "responses": [ { "channel": "email", "status": 200 } ] }
    ```

=== "ui"

    ```json
    {
      "credential_configuration_id": "learcredential.employee.w3c.4",
      "delivery": "ui",
      "grant_type": "urn:ietf:params:oauth:grant-type:pre-authorized_code",
      "email": "titular@empresa.example",
      "payload": { "...": "datos según el catálogo" }
    }
    ```

    ```json
    {
      "responses": [
        {
          "channel": "ui",
          "status": 200,
          "body": { "credential_offer_uri": "openid-credential-offer://?credential_offer_uri=https%3A%2F%2F..." }
        }
      ]
    }
    ```

=== "direct"

    ```json
    {
      "credential_configuration_id": "learcredential.machine.w3c.3",
      "delivery": "direct",
      "email": "responsable@empresa.example",
      "holder_key": {
        "kty": "EC",
        "crv": "P-256",
        "x": "f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU",
        "y": "x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0"
      },
      "payload": { "...": "datos según el catálogo" }
    }
    ```

    ```json
    {
      "responses": [
        {
          "channel": "direct",
          "status": 200,
          "body": { "signed_credential": "eyJzaWdUIjoiMjAyNi0xMS0zMFQxMDo1NDo0Ni45NjQ1Njk3NzZaIiwieDVjIjpb..." }
        }
      ]
    }
    ```

    `signed_credential` va en serialización compacta: JWT para `jwt_vc_json` y SD-JWT para `dc+sd-jwt`. Con `direct`, el proceso queda directamente en `VALID`, o en `ISSUED` si la vigencia empieza en el futuro.

**Guarda el identificador de `Location`** junto al registro del titular en tu sistema: es la referencia para [consultar](query-api.md) o [revocar](revocation-api.md) la atestación.

---

## Renovar la oferta

Una oferta de credencial caduca a los 10 minutos. Si el titular no la ha abierto a tiempo, pide una nueva para el mismo proceso, sin crear otra emisión:

`POST /issuer/api/v1/issuances/{id}/credential-offer`

`{id}` es el identificador del proceso que devolvió la emisión en `Location`. La petición no lleva cuerpo. EUDIStack crea una oferta nueva con el mismo grant, anula la anterior y la entrega con el modo de entrega del proceso:

| Modo del proceso | Qué devuelve |
|---|---|
| `email` | La confirmación del envío de la oferta nueva al correo del titular. |
| `ui` | El `credential_offer_uri` nuevo, con la misma forma que en la emisión. |

Solo se puede renovar mientras el proceso está en borrador (`DRAFT`), es decir, mientras el titular no ha recogido la atestación. En otro estado, o si el modo es `direct`, se rechaza con 409 `offer_not_renewable`. Un proceso que no existe o que está fuera de tu ámbito recibe 404 `issuance_not_found`.

Con `ui`, esto te permite mostrar siempre una oferta vigente: cuando caduca la que muestras, pide otra y sustituye el código QR. Cuando el titular recoge la atestación, la renovación devuelve `offer_not_renewable`: deja de renovar.

---

## Saber cuándo el titular recoge la atestación

EUDIStack no avisa a tu sistema cuando el titular recoge la atestación. Para saberlo, consulta el estado del proceso con la [API de consulta](query-api.md) cada cierto tiempo:

- **Pocos procesos pendientes**: pide el [detalle](query-api.md#detalle-de-una-emision) de cada proceso en `DRAFT` cada minuto. Deja de preguntar cuando cambie a `VALID`, `ISSUED` o `WITHDRAWN`.
- **Muchos procesos pendientes**: pide el [listado](query-api.md#listar-lo-emitido) cada minuto con `life_cycle_status=VALID,ISSUED,WITHDRAWN`. Viene ordenado del cambio más reciente al más antiguo. Recorre las páginas hasta el primer proceso cuyo `updated` sea anterior a tu última lectura. Trata los procesos que encuentres antes de ese punto.

Mientras el proceso siga en `DRAFT`, recuerda que la oferta caduca a los 10 minutos: [renuévala](#renovar-la-oferta) si el titular aún la necesita. Ajusta la frecuencia al [límite de volumen](#errores): 300 peticiones por minuto y organización.

---

## Reintentos e idempotencia

Envía siempre la cabecera `X-Idempotency-Key` con un valor único por emisión, por ejemplo un UUID nuevo. En los reintentos de esa misma emisión, envía el mismo valor. Así puedes reintentar tras un corte de red o un timeout sin emitir dos veces.

| Situación | Comportamiento |
|---|---|
| Misma clave y mismo cuerpo, después de un éxito | Devuelve la misma respuesta, con el mismo `Location`, sin emitir otra atestación. Vale durante 24 horas. |
| Misma clave con otro cuerpo | Se rechaza con 422 `idempotency_key_reused`. |
| Misma clave mientras la primera petición sigue en curso | Se rechaza con 409 `idempotency_in_progress`. Espera y reintenta. |
| Reintento después de un error | Se procesa de nuevo: los errores no se guardan. |

Con `direct`, EUDIStack guarda la respuesta cifrada durante esas 24 horas para poder repetirla. Después la borra.

---

## Errores

Los errores se devuelven como `application/problem+json` (RFC 9457). Programa tu lógica sobre `type`, que es un código estable, no sobre `title` ni `detail`. Una petición rechazada no deja nada creado.

```json
{
  "type": "payload_validation_error",
  "title": "Payload validation failed",
  "status": 400,
  "detail": "Payload validation failed for learcredential.employee.w3c.4",
  "violations": [ { "field": "$", "message": "$: required property 'mandatee' not found" } ]
}
```

| HTTP | `type` | Causa | Qué hacer |
|---|---|---|---|
| 400 | `BAD_REQUEST` | Falta un campo o tiene un formato incorrecto. `violations` indica cuál. | Corrige la petición. |
| 400 | `payload_validation_error` | Los datos no cumplen el esquema del tipo. | Corrige `payload`. |
| 400 | `unsupported_credential_type` | El tipo no existe o no está habilitado en tu tenant. | Revisa `credential_configuration_id`. |
| 400 | `invalid_delivery_mode` | `delivery` no es `email`, `ui` ni `direct`, o lleva varios valores. | Envía un solo modo. |
| 400 | `invalid_grant_type` | `grant_type` no es uno de sus dos valores. | Corrige o quita el campo. |
| 400 | `invalid_validity` | El fin de la vigencia no es posterior al inicio, o supera la duración máxima del tipo. | Ajusta las fechas. |
| 400 | `invalid_holder_key` | Falta la clave del titular cuando se exige, no es una clave pública válida o incluye la parte privada. | Envía solo la clave pública. |
| 400 | `unknown_organization` | `organization` no es una organización de tu tenant. | Revisa el identificador. |
| 401 | `invalid_token`, `authentication_error` | Falta el token, no es válido o ha caducado. | Pide un token nuevo. |
| 403 | `insufficient_permission` | Los poderes de tu credencial no permiten esta emisión. | Revisa los poderes de la credencial de máquina. |
| 403 | `tenant_mismatch` | El tenant de la dirección no es el de tu credencial. | Usa la dirección de tu tenant. |
| 409 | `delivery_mode_not_eligible` | El tipo o el tenant no admiten ese modo de entrega. | Usa otro modo. |
| 409 | `offer_not_renewable` | Al renovar la oferta: el proceso ya no está en borrador o su modo es `direct`. | Deja de renovar. |
| 409 | `idempotency_in_progress` | Otra petición con la misma clave está en curso. | Espera y reintenta. |
| 422 | `idempotency_key_reused` | La misma clave se envió con otro cuerpo. | Usa una clave nueva para cada emisión. |
| 429 | `rate_limited` | Se ha superado el límite de volumen: 300 peticiones por minuto y organización para sistemas. | Espera lo que indique `Retry-After`. |
| 500 | `persistence_failed`, `delivery_failed` | Error interno. | Reintenta más tarde con la misma clave. |
| 503 | `signing_failed`, `status_list_unavailable`, `wallet_delivery_timeout` | Un servicio necesario no está disponible. | Espera `Retry-After` y reintenta con la misma clave. |

??? question "Solución de problemas"

    | Síntoma | Causa probable | Resolución |
    |---|---|---|
    | 400 `unsupported_credential_type` | El tipo no está habilitado en tu tenant | Comprueba los metadatos de tu tenant (ver el [catálogo](../issuer/catalog.md)) y pide que lo habiliten |
    | 400 `invalid_holder_key` con un tipo de máquina | Falta `holder_key` | Envía la clave pública de la máquina en todos los modos |
    | 409 `delivery_mode_not_eligible` con `direct` | El tipo queda ligado al wallet del titular | Usa `email` o `ui` |
    | 403 `insufficient_permission` al emitir una certificación | Tu credencial no tiene el poder `Certification · Attest` | Pide ese poder a tu interlocutor de EUDIStack |
    | 401 tras funcionar un rato | El `access_token` ha caducado (15 minutos) | Pide otro y repite la llamada |

??? warning "Consideraciones de seguridad"
    - La clave privada de la credencial de máquina es la identidad de tu sistema: guárdala en un gestor de secretos, nunca en el código ni en los registros. Si se compromete, avisa para revocar la credencial.
    - Envía en `holder_key` solo la clave **pública**. La clave privada nunca sale del dispositivo que la custodia.
    - Con `direct`, trata la atestación firmada de la respuesta como un dato personal del titular.

---

## Próxima versión

Esto está definido pero aún no desplegado:

- **`direct` para los tipos ligados al wallet del titular**, como el empleado. Enviarás la clave pública del titular en `holder_key` y recibirás la atestación firmada. Hoy estos tipos responden `409 delivery_mode_not_eligible` con `direct`.

---

## Siguientes pasos

- Comprueba el estado de lo emitido: [Consultar](query-api.md).
- Revoca una atestación cuando deja de ser válida: [Revocar](revocation-api.md).
- Consulta todos los campos, respuestas y códigos de error en el [contrato de la API de emisión](../api-reference/issuer.md#api-de-emision).
