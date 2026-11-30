# Referencia API

Las APIs públicas de EUDIStack están organizadas por servicio. Cada una se expone vía OpenAPI 3.0; en cada página de servicio encontrarás los enlaces a su documentación y especificación OpenAPI disponibles según el entorno.

<div class="grid cards" markdown>

-   :material-certificate-outline: [**Issuer API**](issuer.md)

    Emisión, consulta y revocación de atestaciones, y listas de estado. Contratos OpenAPI interactivos.

-   :material-shield-check: [**Verifier API**](verifier.md)

    Solicitudes de presentación (OID4VP), validación de credenciales.

-   :material-wallet-outline: [**Wallet (EBW) API**](wallet-ebw.md)

    APIs server-side del European Business Wallet (gestión de claves, dispositivos, etc.).

</div>

## Convenciones comunes

??? info "Convenciones que aplican a todos los endpoints"

    - **Autenticación**: `Authorization: Bearer <access_token>`. Para sistemas, el token lo emite el Verifier con el grant `client_credentials` y la credencial de máquina (ver [Autenticación M2M](../issuer/authentication.md)).
    - **Tenant**: EUDIStack lo deduce de la dirección: `https://<tenant>.eudistack.net` en producción y `https://<tenant>.stg.eudistack.net` en pruebas. No envíes cabecera de tenant.
    - **Errores**: `application/problem+json` (RFC 9457). Programa tu lógica sobre `type`.
    - **Versionado**: en la ruta (`/api/v1/...`). Un cambio incompatible incrementa la versión.
