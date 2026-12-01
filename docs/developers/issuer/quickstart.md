# Inicio rápido: tu primera emisión

En unos minutos emites una atestación en el sandbox, la abres en el wallet web y consultas su estado. Usarás `curl` y el script de [Autenticación M2M](authentication.md).

??? info "Requisitos previos"
    - Tu credencial de máquina para el tenant `sandbox`, tu clave privada y tu `client_id`. Ver [Preparar el acceso](access.md).
    - El script `get_token.py` de [Autenticación M2M](authentication.md#script-de-ejemplo-python), con Python 3 y `pip install cryptography requests`.
    - `curl` y `jq`.

---

## 1. Pide un token

```bash
export TENANT=https://sandbox.stg.eudistack.net
export TOKEN=$(python get_token.py $TENANT clave-privada.pem credencial.jwt | jq -r .access_token)
```

El token dura 15 minutos. Si una llamada responde 401, repite este paso.

## 2. Emite una atestación

Emite una atestación de empleado (`learcredential.employee.w3c.4`) para ti mismo. Con `delivery: ui`, la API te devuelve la oferta en lugar de enviarla por correo. 

Sustituye el `mandator` por los datos de tu organización, tal como están en tu credencial de máquina. Pon tu correo en `email` y en `mandatee.email`.

```bash
curl -s -D cabeceras.txt -X POST $TENANT/issuer/api/v1/issuances \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -d '{
    "credential_configuration_id": "learcredential.employee.w3c.4",
    "delivery": "ui",
    "grant_type": "urn:ietf:params:oauth:grant-type:pre-authorized_code",
    "email": "tu-correo@empresa.example",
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
        "lastName": "Prueba",
        "email": "tu-correo@empresa.example"
      },
      "power": [
        { "type": "domain", "domain": "sandbox", "function": "ProductOffering", "action": ["Create", "Update"] }
      ]
    }
  }' | tee respuesta.json | jq
```

```json
{
  "responses": [
    {
      "channel": "ui",
      "status": 200,
      "body": {
        "credential_offer_uri": "openid-credential-offer://?credential_offer_uri=https%3A%2F%2Fsandbox.stg.eudistack.net%2Fissuer%2Foid4vci%2Fv1%2Fcredential-offer%2FVwwSFXMjQOa-s7OC5zPDSQ"
      }
    }
  ]
}
```

Guarda el identificador del proceso, que llega en la cabecera `Location`:

```bash
export ID=$(grep -i '^location:' cabeceras.txt | tr -d '\r' | awk -F/ '{print $NF}')
echo $ID
```

## 3. Ábrela en el wallet

Convierte la oferta en un enlace al wallet web del sandbox y ábrelo en el navegador:

```bash
jq -r '.responses[0].body.credential_offer_uri' respuesta.json \
  | sed "s|^openid-credential-offer://|$TENANT/wallet/protocol/callback|"
```

Inicia sesión en el wallet y acepta la atestación. Si el wallet te pide un código, te llega por correo. La oferta caduca a los 10 minutos: si caduca, ve al paso 5.

## 4. Consulta su estado

```bash
curl -s $TENANT/issuer/api/v1/issuances/$ID -H "Authorization: Bearer $TOKEN" | jq '{procedure_id, lifeCycleStatus}'
```

```json
{
  "procedure_id": "fc3518e4-0661-4170-b48c-915ea3204cd4",
  "lifeCycleStatus": "DRAFT"
}
```

Mientras no la recoges, el estado es `DRAFT`. Cuando la aceptas en el wallet, pasa a `VALID`.

## 5. Si la oferta caduca, renuévala

```bash
curl -s -X POST $TENANT/issuer/api/v1/issuances/$ID/credential-offer -H "Authorization: Bearer $TOKEN" | jq
```

La respuesta trae un `credential_offer_uri` nuevo. Repite el paso 3 con él.

## 6. Revócala (opcional)

Cuando la atestación está `VALID`, puedes revocarla. Es irreversible:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST $TENANT/issuer/api/v1/issuances/$ID/revocation \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"reason": "Prueba del inicio rápido"}'
```

La respuesta es `204`, sin cuerpo. El proceso pasa a `REVOKED`.

---

## Siguientes pasos

- Elige el modo de entrega de tu caso y gestiona reintentos y errores: [Emitir y entregar](../guides/issuance-api.md).
- Mira qué datos lleva cada tipo de atestación: [Catálogo de tipos](catalog.md).
- Integra la consulta y la revocación en tus procesos: [Consultar](../guides/query-api.md) y [Revocar](../guides/revocation-api.md).
