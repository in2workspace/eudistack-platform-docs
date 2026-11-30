# Verificar una presentación (OID4VP)

Esta guía muestra cómo pedir a un wallet que presente una credencial al Verifier y cómo recoger el resultado.

!!! info "Para emitir atestaciones"
    Si lo que necesitas es emitir, consultar o revocar atestaciones, empieza por [Integrar con el Emisor](../issuer/index.md) y su [inicio rápido](../issuer/quickstart.md).

## Paso 1: Iniciar la verificación

=== "Request"

    ```http
    POST https://sandbox.stg.eudistack.net/verifier/api/v1/authorization-request
    ```

=== "Response"

    ```json
    {
      "session_id": "abc123",
      "request_uri": "openid-vp://verifier/request/abc123",
      "expires_in": 120
    }
    ```

    > **Nota:** el valor de `session_id` es el `{id}` que se usa en la **Opción B: Polling** (`GET /verifier/oid4vp/auth-request/{id}`).

Abre el Wallet:

1. Escanea o copia la solicitud del Verifier.
2. Selecciona la credencial a presentar.

## Paso 2: Recoger el resultado

Existen dos formas de obtener el resultado.

=== "Opción A: Callback"

    El Verifier envía el resultado a tu `redirect_uri` cuando el Wallet completa la presentación:

    ```http
    POST /oid4vp/auth-response
    Content-Type: application/x-www-form-urlencoded
    ```

    El Verifier responde con redirección:

    ```json
    {
      "redirect_uri": "https://tu-app.com/callback?code=abc&state=xyz"
    }
    ```

=== "Opción B: Polling"

    Consulta el estado de la verificación por ID de sesión usando el endpoint de estado/resultado de verificación documentado en la referencia del Verifier.

    No uses `GET /verifier/oid4vp/auth-request/{id}` para este paso: ese endpoint se utiliza para recuperar la presentation request JWT del Wallet, no para consultar el resultado de la verificación.

    La respuesta de polling tendrá un formato similar a este:

    ```json
    {
      "verified": true,
      "credential_type": "learcredential.employee.sd.1"
    }
    ```

## Próximos pasos

- [Conceptos: OID4VP](../concepts/oid4vp.md)
- [OIDC IdP: login con credencial](../guides/oidc-idp.md)
- [Referencia de la API del Verifier](../api-reference/verifier.md)
