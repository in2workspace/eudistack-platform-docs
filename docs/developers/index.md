# Documentación para developers

EUDIStack es una plataforma SaaS multi-tenant para emitir, custodiar y verificar atestaciones digitales conformes a eIDAS 2.0. Esta sección es para los equipos que integran sus sistemas con EUDIStack. Elige qué quieres integrar:

<div class="grid cards" markdown>

-   :material-certificate-outline: [**Emitir atestaciones**](issuer/index.md)

    Tu backend emite atestaciones con el Emisor, las entrega al titular, consulta su estado y las revoca. Empieza por la [visión general](issuer/index.md) o ve al [inicio rápido](issuer/quickstart.md).

-   :material-login: [**Iniciar sesión con una credencial**](guides/oidc-idp.md)

    Tu aplicación usa el Verifier como proveedor OIDC: el usuario inicia sesión presentando una credencial desde su wallet. También [SSO entre aplicaciones](guides/sso-multi-app.md) y [SCIM](guides/scim-provisioning.md).

-   :material-wallet-outline: [**Wallet**](api-reference/wallet-ebw.md)

    APIs server-side del European Business Wallet.

-   :material-book-open-page-variant: [**Conceptos**](concepts/index.md)

    Los protocolos en los que se basa EUDIStack: OID4VCI, OID4VP, SD-JWT VC, DPoP y multi-tenant. Útiles como referencia; no hacen falta para empezar.

</div>

---

## Entornos

Prueba tu integración en el [sandbox](getting-started/sandbox.md) antes de pasar a tu tenant de producción. Cada tenant tiene su propia dirección:

| Entorno | Dirección del tenant | Ejemplo |
|---|---|---|
| Pruebas (`stg`) | `https://<tenant>.stg.eudistack.net` | `https://sandbox.stg.eudistack.net` |
| Producción | `https://<tenant>.eudistack.net` | `https://empresa.eudistack.net` |

## ¿Algo no funciona?

Revisa la [solución de problemas para developers](troubleshooting.md): cubre los errores más habituales con su causa y su solución.

!!! eudistack "EUDIStack es SaaS"
    No necesitas desplegar nada. Trabajamos en modo gestionado: tú integras tus sistemas con nuestras APIs y nosotros operamos la plataforma. Si necesitas un entorno aislado, te aprovisionamos un **tenant dedicado** con sus propias URLs, base de datos y configuración.
