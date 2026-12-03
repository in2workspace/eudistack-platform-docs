# Catálogo de tipos

Cada tenant tiene un **catálogo** con los tipos de atestación que puede emitir. Al emitir, indicas el tipo en `credential_configuration_id` y sus datos en `payload`. Esta página describe los tipos genéricos de EUDIStack, tal como están en el tenant `sandbox`.

## Qué tipos tiene tu tenant

El Emisor publica los tipos habilitados en tu tenant en sus metadatos. No hace falta autenticación:

```bash
curl -s https://sandbox.stg.eudistack.net/.well-known/openid-credential-issuer/issuer \
  | jq '.credential_configurations_supported | keys'
```

Si necesitas un tipo que no aparece, pídelo a tu interlocutor de EUDIStack. Si el tipo no está habilitado, la API responde `400 unsupported_credential_type`.

## Resumen

El catálogo de tu tenant puede limitar los modos de entrega de un tipo. Si el modo no está admitido, la API responde `409 delivery_mode_not_eligible`.

| `credential_configuration_id` | Qué es | Formato | Modos de entrega | Vigencia por defecto |
|---|---|---|---|---|
| `learcredential.employee.w3c.4` | Empleado de una organización y sus poderes | `jwt_vc_json` | `email`, `ui` | 365 días |
| `learcredential.employee.sd.1` | Lo mismo, en SD-JWT VC | `dc+sd-jwt` | `email`, `ui` | 365 días |
| `learcredential.machine.w3c.3` | Sistema o servicio de una organización y sus poderes | `jwt_vc_json` | `email`, `ui`, `direct` | 365 días |
| `learcredential.machine.sd.1` | Lo mismo, en SD-JWT VC | `dc+sd-jwt` | `email`, `ui`, `direct` | 365 días |
| `gx.labelcredential.w3c.2` | Certificación de cumplimiento de un producto (Gaia-X) | `jwt_vc_json` | `email`, `ui`, `direct` | 365 días |

- **Empleado**: la atestación queda ligada a la clave del wallet del titular, que demuestra que la controla al recogerla. Por eso no admite `direct`.
- **Máquina**: queda ligada a la clave pública que envías en `holder_key`. `holder_key` es **obligatorio en los tres modos**, porque una máquina no tiene wallet que aporte su clave.
- **Certificación de producto**: no queda ligada a ninguna clave. Para emitirla, tu credencial necesita el poder `Certification · Attest` en el dominio de tu tenant. Sin él, la respuesta es `403 insufficient_permission`.

La vigencia empieza al emitir y dura los días por defecto del tipo. EUDIStack solo aplica las fechas `validFrom` y `validUntil` del `payload` si el catálogo de tu tenant permite fijarlas para ese tipo. Si no lo permite, las ignora.

---

## Atestación de empleado

`learcredential.employee.w3c.4` y `learcredential.employee.sd.1` llevan el mismo `payload`:

| Campo | Obligatorio | Descripción |
|---|---|---|
| `mandator` | Sí | La organización que da los poderes. |
| `mandator.organizationIdentifier` | Sí | NIF con el prefijo de país, por ejemplo `VATES-B12345678`. |
| `mandator.organization`, `commonName`, `country`, `email`, `serialNumber` | No | Denominación, nombre, país en dos letras, correo y número de identificación. |
| `mandatee` | Sí | La persona que recibe los poderes. |
| `mandatee.firstName`, `lastName`, `email` | No | Nombre, apellidos y correo del empleado. |
| `mandatee.employeeId` | No | Identificador interno del empleado. |
| `power` | Sí | Lista de poderes: cada uno con `type`, `domain`, `function` y `action`. |

```json
{
  "credential_configuration_id": "learcredential.employee.w3c.4",
  "delivery": "email",
  "email": "ana.garcia@empresa.example",
  "payload": {
    "mandator": {
      "organizationIdentifier": "VATES-B12345678",
      "organization": "Empresa Ejemplo, S.A.",
      "commonName": "Empresa Ejemplo, S.A.",
      "country": "ES",
      "email": "contacto@empresa.example",
      "serialNumber": "B12345678"
    },
    "mandatee": {
      "firstName": "Ana",
      "lastName": "García",
      "email": "ana.garcia@empresa.example"
    },
    "power": [
      { "type": "domain", "domain": "sandbox", "function": "ProductOffering", "action": ["Create", "Update"] }
    ]
  }
}
```

Hay poderes que tu sistema no puede conceder. Con el poder de organización (`type: domain`, ver [el poder de tu credencial](access.md#el-poder-de-tu-credencial)) no puedes conceder `Onboarding · Execute` ni `Certification · Attest`. Con el poder de tenant (`type: organization`) puedes conceder los dos con `type: domain`, pero no `Onboarding · Execute` con `type: organization`.

---

## Atestación de máquina

`learcredential.machine.w3c.3` y `learcredential.machine.sd.1`:

| Campo | Obligatorio | Descripción |
|---|---|---|
| `holder_key` (fuera de `payload`) | Sí, en todos los modos | Clave pública P-256 de la máquina en JWK: `kty`, `crv`, `x` e `y`, sin `d`. |
| `mandator` | Sí | La organización. `organizationIdentifier` es obligatorio. Mismos campos que en el empleado. |
| `mandatee` | Sí | La máquina. |
| `mandatee.domain` | Sí | Dominio del sistema, por ejemplo `https://rrhh.empresa.example`. |
| `mandatee.ipAddress` | No | Dirección IP del sistema. |
| `mandatee.serviceId` | No | Identificador interno del servicio. Solo en `learcredential.machine.sd.1`. |
| `power` | Sí | Lista de poderes. |

```json
{
  "credential_configuration_id": "learcredential.machine.w3c.3",
  "delivery": "direct",
  "email": "responsable@empresa.example",
  "holder_key": { "kty": "EC", "crv": "P-256", "x": "nwXuj7lneoJIyc_Te5sETJRjzkVMxeBHu8YfTvC5ae4", "y": "ecSmRm98lH2ha6ooaaIPqf9Oyn8e8IWcnRMZp9XLC4E" },
  "payload": {
    "mandator": {
      "organizationIdentifier": "VATES-B12345678",
      "organization": "Empresa Ejemplo, S.A.",
      "country": "ES"
    },
    "mandatee": { "domain": "https://facturacion.empresa.example" },
    "power": [
      { "type": "domain", "domain": "sandbox", "function": "ProductOffering", "action": ["Create"] }
    ]
  }
}
```

En `email`, la dirección es la de la persona responsable de la máquina. EUDIStack rellena `mandatee.id` con el `did:key` de `holder_key`.

---

## Certificación de producto

`gx.labelcredential.w3c.2`. El `payload` lleva el sujeto en `credentialSubject`:

| Campo | Obligatorio | Descripción |
|---|---|---|
| `credentialSubject.id` | Sí | Identificador del producto certificado, por ejemplo un `urn:uuid:`. |
| `credentialSubject.gx:labelLevel` | Sí | Nivel de la etiqueta: `BL`, `P` o `P+`. |
| `credentialSubject.gx:engineVersion` | Sí | Versión del motor de cumplimiento. |
| `credentialSubject.gx:rulesVersion` | Sí | Versión de las reglas. |
| `credentialSubject.gx:compliantCredentials` | Sí | Lista de atestaciones evaluadas: `id`, `type` y `gx:digestSRI` de cada una. |
| `credentialSubject.gx:validatedCriteria` | Sí | Lista de criterios cumplidos (URI). |

```json
{
  "credential_configuration_id": "gx.labelcredential.w3c.2",
  "delivery": "direct",
  "email": "certificacion@empresa.example",
  "payload": {
    "credentialSubject": {
      "id": "urn:uuid:3b8f3a5e-2c6d-4f1a-9a7e-1d2c3b4a5f60",
      "gx:labelLevel": "BL",
      "gx:engineVersion": "1.0.0",
      "gx:rulesVersion": "1.0.0",
      "gx:compliantCredentials": [
        { "id": "urn:uuid:8f1e2d3c-4b5a-4c6d-8e7f-9a0b1c2d3e4f", "type": "gx:LegalPerson", "gx:digestSRI": "sha256-..." }
      ],
      "gx:validatedCriteria": ["https://w3id.org/gaia-x/criteria#P1.1.1"]
    }
  }
}
```

---

## Identificadores de búsqueda

Un tipo puede declarar **identificadores de búsqueda**: datos de la atestación por los que se buscan sus emisiones con la [API de consulta](../guides/query-api.md#buscar-por-la-persona), por ejemplo el DNI del titular o el NIF de la organización que da los poderes.

- Cada identificador tiene un `name`, que es el valor de `identifier_type` en la búsqueda, y un `field`, la ruta del dato en la atestación.
- Los nombres los elige quien administra el tenant: en minúsculas, cifras y `_`, hasta 50 caracteres. Cada tenant tiene los suyos.
- Al añadir un identificador, EUDIStack lo calcula también para lo ya emitido de ese tipo, en unos minutos.
- EUDIStack no guarda el valor en claro, solo una huella con una clave propia de tu tenant.

Para ver los identificadores de tu tenant, ver [Qué identificadores tiene tu tenant](../guides/query-api.md#que-identificadores-tiene-tu-tenant). Para añadir uno, pídelo a tu interlocutor de EUDIStack.

---

## Si el `payload` no es válido

Si el `payload` no cumple el esquema del tipo, la API responde `400 payload_validation_error`. `violations` dice qué falta o qué sobra:

```json
{
  "type": "payload_validation_error",
  "title": "Payload validation failed",
  "status": 400,
  "detail": "Payload validation failed for learcredential.employee.w3c.4",
  "violations": [
    { "field": "$", "message": "$: required property 'mandatee' not found" }
  ]
}
```

No envuelvas los campos en `mandate`: el Emisor lo hace por ti. Con `"payload": {"mandate": {...}}`, la respuesta es este mismo error.
