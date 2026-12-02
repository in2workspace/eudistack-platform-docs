# Integrar con el Emisor

El Emisor (Issuer) de EUDIStack firma atestaciones digitales en nombre de tu organización y las entrega a sus titulares. Tu sistema lo usa por API, sin pasar por el Portal de Emisión ni por el Portal de Administración. Esta sección te explica todo lo que necesitas para integrarlo, en el orden en que lo vas a necesitar.

---

## Qué puedes hacer

| Operación | Para qué | API |
|---|---|---|
| **Emitir** | Crear una atestación para un titular y entregarla por correo, como oferta en tu aplicación o firmada en la respuesta. | [Emitir y entregar](../guides/issuance-api.md) |
| **Renovar la oferta** | Dar una oferta nueva a un titular que no ha recogido la atestación a tiempo. | [Emitir y entregar](../guides/issuance-api.md#renovar-la-oferta) |
| **Consultar** | Ver el estado y los datos de lo emitido. | [Consultar](../guides/query-api.md) |
| **Revocar** | Invalidar una atestación vigente, por ejemplo por una baja. | [Revocar](../guides/revocation-api.md) |

Los verificadores comprueban si una atestación sigue vigente en las **listas de estado** que publica el Emisor. Tu sistema no tiene que hacer nada con ellas: la revocación las actualiza.

---

## Cómo encaja tu sistema

```mermaid
sequenceDiagram
    autonumber
    participant S as Tu sistema
    participant V as Verifier de tu tenant
    participant I as Emisor de tu tenant
    participant W as Wallet del titular

    S->>V: Pide un token con su credencial de máquina
    V-->>S: access_token
    S->>I: Emite (Bearer access_token)
    I-->>S: 200 + Location
    I-)W: Oferta por correo o mediante tu aplicación
    W->>I: Recoge la atestación (OpenID4VCI)
    S->>I: Consulta o revoca con el identificador de Location
```

- Tu sistema se identifica con una **credencial de máquina** que te emitimos al darte de alta. No hay usuario ni contraseña ni secreto compartido.
- El **tenant** es tu espacio en EUDIStack. Sale de la dirección: `https://<tenant>.stg.eudistack.net` en pruebas y `https://<tenant>.eudistack.net` en producción. No envíes ninguna cabecera de tenant.
- Lo que puedes hacer depende de los **poderes** de tu credencial de máquina.
- El wallet y el Emisor hablan entre ellos con OpenID4VCI. Tu sistema no llama a esos endpoints.

---

## El ciclo de vida de una atestación

Cada emisión crea un **proceso de emisión** con un identificador. La API lo devuelve en la cabecera `Location` de la respuesta. **Guárdalo junto al registro del titular**: es la referencia para consultar, renovar la oferta y revocar.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> DRAFT: emitir con email o ui
    [*] --> VALID: emitir con direct
    DRAFT --> VALID: el titular la recoge en su wallet
    DRAFT --> ISSUED: la recoge, vigencia futura
    DRAFT --> WITHDRAWN: se retira
    ISSUED --> VALID: empieza la vigencia
    VALID --> REVOKED: revocar
    VALID --> EXPIRED: termina la vigencia
    WITHDRAWN --> ARCHIVED
    REVOKED --> ARCHIVED
    EXPIRED --> ARCHIVED
```

| Estado | Significado |
|---|---|
| `DRAFT` | Emisión creada. El titular aún no ha recogido la atestación. Puedes renovar la oferta. |
| `ISSUED` | Atestación entregada con una fecha de inicio de vigencia futura. |
| `VALID` | Atestación vigente. Es el único estado que se puede revocar. |
| `REVOKED` | Atestación revocada. Es definitivo. |
| `EXPIRED` | Atestación caducada. |
| `WITHDRAWN` | Emisión retirada antes de que el titular la recogiera. |
| `ARCHIVED` | Proceso terminado y archivado. |

---

## Los tres modos de entrega

| Modo | Qué hace EUDIStack | Cuándo usarlo |
|---|---|---|
| `email` | Envía al titular un correo con la oferta. El titular la guarda en su wallet desde el correo. | El titular es una persona y no está delante de tu aplicación. |
| `ui` | Te devuelve la oferta (`credential_offer_uri`). Tu aplicación la muestra, por ejemplo como código QR. | El titular está usando tu aplicación en ese momento. |
| `direct` | Firma la atestación y te la devuelve en la respuesta, sin wallet de por medio. | El titular es una máquina o un objeto, como un servicio o un producto. |

Con `email` y `ui`, el wallet del titular demuestra que controla su clave al recoger la atestación. Con `direct`, no hay wallet: los tipos que exigen esa prueba no admiten `direct`. El [catálogo de tipos](catalog.md) indica qué modos admite cada tipo.

---

## Tu recorrido

1. **[Prepara el acceso](access.md)**: genera tu par de claves y pide tu credencial de máquina.
2. **[Autentícate](authentication.md)**: obtén un `access_token` del Verifier, por HTTP o con el [SDK Java](../verifier/m2m.md#sdk-java).
3. **[Haz tu primera emisión](quickstart.md)** en el sandbox, con `curl`, en unos minutos.
4. **Construye tu integración** con las guías: [emitir y entregar](../guides/issuance-api.md), [consultar](../guides/query-api.md) y [revocar](../guides/revocation-api.md). Los datos de cada tipo están en el [catálogo](catalog.md).
5. **Ve a producción** con la [referencia de la API](../api-reference/issuer.md): errores, reintentos y límites de volumen.

!!! info "Lo que describen estas páginas"
    Estas páginas describen lo que funciona hoy en el entorno de pruebas (`stg`). Cuando algo está definido pero aún no desplegado, cada guía explica cómo será en su sección «Próxima versión».
