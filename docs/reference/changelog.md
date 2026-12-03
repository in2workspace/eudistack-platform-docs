# Changelog

Aquí encontrarás un resumen de las novedades y mejoras más relevantes de la plataforma EUDIStack, organizado por versión y componente. Si necesitas el detalle técnico completo de cada componente, puedes consultar los changelogs individuales en GitHub.

---

## Componentes de la plataforma

??? "Issuer"
    === "v.3"
        **Plataforma multi-organización y emisión avanzada**

        Esta familia de versiones transformó el emisor en una plataforma robusta capaz de servir a múltiples organizaciones de forma simultánea, con soporte para entornos empresariales exigentes y despliegues en la nube.

        **Novedades principales para integradores:**

        - **Soporte multi-organización (multi-tenant):** La plataforma puede ahora gestionar múltiples organizaciones de forma completamente aislada. Cada organización tiene su propio espacio de datos, configuración y usuarios, sin interferencias entre sí.

        - **Roles de administración más completos:** Se han definido tres niveles de acceso claros — administrador de plataforma, administrador de organización y usuario operativo (LEAR) — para que cada actor tenga exactamente los permisos que necesita.

        - **Integración con servicios de firma cualificada (QTSP):** Las organizaciones pueden ahora delegar la firma de credenciales en proveedores de firma electrónica cualificada externos, eliminando la necesidad de gestionar certificados localmente.

        - **Compatibilidad con los últimos estándares:** Se ha migrado al formato de credenciales VCDM 2.0 y mejorada la compatibilidad con SD-JWT y DPoP, los estándares más actuales del ecosistema EUDI.

        - **Despliegue en la nube mejorado:** Correcciones y ajustes para un despliegue más fiable en entornos AWS, incluyendo la resolución correcta de dominios en configuraciones multi-organización.

        - **Comunicaciones más fiables:** Se han modernizado las plantillas de correo electrónico y los flujos de oferta de credenciales, mejorando la experiencia del usuario final.

        - **Observabilidad integrada:** Se ha incorporado trazabilidad distribuida (OpenTelemetry) para facilitar el diagnóstico y monitorización en producción.

        **Novedades desde mayo de 2026 (3.6.9 – 3.16.3):**

        - **Entrega directa de credenciales:** Además de la oferta por correo (`email`) o en pantalla (`ui`), la credencial firmada puede devolverse directamente en la respuesta de la API (`direct`). Cada emisión usa un solo modo de entrega, y cada organización elige qué modos admite por tipo de credencial.

        - **Cambios en la API de emisión que obligan a adaptar las integraciones:** `POST /api/v1/issuances` acepta un único valor en `delivery` y responde `200` con `Location` y una entrada en `responses`. `holder_key` es la clave pública JWK directamente, sin envoltorio `jwk`.

        - **Renovar la oferta de credencial:** `POST /api/v1/issuances/{id}/credential-offer` genera una oferta nueva para una emisión pendiente y anula la anterior.

        - **Consulta de emisiones:** El listado `GET /api/v1/issuances` es ahora paginado (cambia su respuesta), y `POST /api/v1/issuances/search` permite buscar con filtros.

        - **Revocación con motivo:** `POST /api/v1/issuances/{id}/revocation` revoca una emisión y registra quién y por qué. La revocación puede lanzarse también desde una cola de mensajes. `POST /w3c/v1/credentials/status/revoke` queda obsoleto.

        - **Autorización por poderes:** Emitir, consultar y revocar se autoriza según los poderes de la credencial de quien llama y la organización de cada emisión.

        - **Catálogo de atestaciones por organización:** Nueva API `/api/v1/attestation-catalog` para habilitar y configurar los tipos de cada organización, incluida la validez de las credenciales. Una organización sin catálogo configurado no tiene ningún tipo habilitado. `/api/v1/backoffice/credential-catalog` queda obsoleto.

        - **Firma con clave propia:** Además de un proveedor de firma cualificada, una organización puede firmar sus credenciales con su propia clave en AWS KMS.

        - **Emisión desatendida entre sistemas:** Los clientes de API autenticados como máquina pueden solicitar emisiones sin intervención de un usuario.

        - **Límites e idempotencia compartidos:** Los límites de volumen por persona y por organización y la idempotencia de las emisiones (24 horas) se aplican igual en todas las instancias.

        - **Auditoría:** Emisiones, revocaciones, consultas y firmas dejan eventos de auditoría.

        - **Conformidad con OID4VCI 1.0 Final:** PAR obligatorio, errores con el formato estándar de OAuth y OID4VCI, metadatos publicados según la especificación y listas de estado (Token Status List) legibles por cualquier lector conforme.

        - **Seguridad reforzada:** Se verifica criptográficamente la firma que devuelve el proveedor de firma cualificada, y las peticiones repetidas ya no pueden reutilizarse entre organizaciones.

        - **Correos renovados:** Nuevo diseño con la marca de cada organización, enviados en el idioma configurado para ella.

        - **Cadena de suministro:** Inventario de software (SBOM CycloneDX) y control de licencias en cada versión; se han sustituido las dependencias con licencias no admitidas.

---

??? "Verifier"

    === "v.3"

        **Verifier multi-organización con seguridad reforzada**

        La serie v.3 representa una renovación profunda del verifier, con el foco en seguridad, compatibilidad con los estándares más recientes y capacidad de servir a múltiples organizaciones.

        **Novedades principales para integradores:**

        - **Arquitectura renovada y más mantenible:** Se ha reorganizado el código en módulos bien delimitados, lo que facilita las integraciones y reduce el riesgo de regresiones. Se ha actualizado a las últimas versiones de Java y Spring Boot.

        - **Seguridad reforzada en todos los niveles:** Se han implementado múltiples capas de protección, entre ellas: autenticación mejorada con PKCE, protección contra ataques de redirección, limitación de peticiones por IP, rotación de tokens de refresco y cabeceras HTTP de seguridad. La verificación criptográfica cubre SD-JWT, Token Status Lists y algoritmos RSA y EC.

        - **Soporte completo para los últimos estándares de credenciales:** Compatibilidad simultánea con VCDM 1.1 y 2.0, soporte para SD-JWT VC (RFC 9901), DCQL y credenciales genéricas sin dependencias de esquemas propietarios.

        - **Flujo de presentación mejorado:** Sustitución de WebSockets por Server-Sent Events (SSE) para el flujo de autenticación entre dispositivos, con mayor estabilidad y compatibilidad.

        - **Personalización visual configurable externamente:** El frontal puede ahora configurarse y personalizarse (logos, colores, traducciones) sin necesidad de modificar el código del verifier.

        - **Despliegue multi-organización en la nube:** Compatibilidad con AWS CloudFront y ALB, incluyendo el enrutamiento correcto para despliegues con múltiples organizaciones.

        - **Documentación de API disponible:** La API REST está ahora documentada con OpenAPI/Swagger.

        **Novedades desde mayo de 2026 (3.1.6 – 3.5.2):**

        - **Inicio de sesión con certificado cualificado:** Además del wallet, una aplicación puede ofrecer el login con un certificado cualificado del usuario, si su organización lo habilita.

        - **Nivel de garantía eIDAS:** La aplicación puede pedir un nivel con `acr_values`, y los tokens indican el nivel y el método de autenticación (`acr`, `amr`). Una sesión SSO solo se reutiliza si su método y su nivel valen para el nuevo login.

        - **Presentaciones SD-JWT con KB-JWT obligatorio:** El Verifier rechaza una presentación SD-JWT sin la prueba de posesión del titular.

        - **Auditoría:** Los inicios de sesión, también los de máquina y con certificado, dejan eventos de auditoría.

        - **SSO entre aplicaciones de una misma organización:** Tras presentar la credencial una vez, el resto de aplicaciones reutilizan la sesión sin volver a pedirla, incluso con el wallet en otro dispositivo. Desde la 3.4.0 basta con el login OIDC estándar, sin `prompt=none`. Incluye cierre de sesión único (Single Logout y Back-Channel Logout), autenticación fresca con `max_age` y corte de emergencia de todas las sesiones de una organización. Consulta la guía de [SSO entre aplicaciones](../developers/guides/sso-multi-app.md).

        - **Dominio propio por organización:** Cada organización puede usar el Verifier desde su propio dominio.

        - **Clientes máquina a máquina más sencillos y seguros:** Los clientes que se autentican con su credencial ya no necesitan registro previo, el aislamiento entre organizaciones se aplica en ambos sentidos y cada intento, aceptado o rechazado, queda auditado.

        - **Validación de SD-JWT VC contra su esquema:** La credencial se identifica por su `vct` y solo se exigen los atributos obligatorios que la consulta DCQL ha pedido.

        - **Respuestas OIDC más completas:** Todas las redirecciones llevan `iss` (RFC 9207) y, en los errores, `error_description`. El `auth_time` del ID Token es el del login original.

        - **Login con QR más fiable:** Códigos QR más cortos y fáciles de escanear, cuenta atrás que no se congela en la nube y vuelta a la aplicación de origen si el login caduca.

        - **Compatibilidad con credenciales DOME:** Lectura simultánea de credenciales DOME en formato anterior y actualizado, cada una activable por separado.

        - **Privacidad en los registros:** Se enmascaran los datos personales y secretos en logs y trazas.

        - **Cadena de suministro:** Inventario de software (SBOM CycloneDX) y control de licencias en cada versión; se ha eliminado la única dependencia con licencia GPL.

    === "v.2"

        **Estabilización de flujos de autenticación y experiencia visual**

        La rama v.2 consolidó los flujos de autenticación estándar y mejoró la personalización visual del verifier.

        **Novedades principales:**

        - **Flujos de autenticación más robustos:** Implementación completa del flujo de Authorization Code con PKCE, soporte para tokens de refresco, validaciones de audiencia y nonce para presentaciones verificables.

        - **Compatibilidad ampliada con tipos de credenciales:** Soporte para nuevos tipos de credenciales empresariales y de máquina, junto con validaciones de revocación y expiración.

        - **Personalización visual dinámica:** Logos, favicons y colores configurables por organización, con soporte de internacionalización basado en el idioma del navegador del usuario.

        - **Mejoras de accesibilidad y diseño responsive.**

    === "v.1"

        **Funcionalidades base del verifier**

        La rama v.1 introdujo las capacidades fundamentales para la verificación de credenciales descentralizadas.

        **Funcionalidades iniciales:**

        - Implementación de OpenID Connect y OpenID for Verifiable Presentations (OID4VP).
        - Soporte para autenticación persona-a-máquina y máquina-a-máquina.
        - Login mediante código QR.
        - Verificación de presentaciones y credenciales verificables, incluyendo revocación y firma.
        - Primera versión del frontal de login con branding corporativo.

---

??? "EUDI Wallet"

    === "v.3"

        **Wallet multi-organización con experiencia móvil optimizada**

        La serie v.3 convirtió el wallet en una aplicación adaptable a múltiples organizaciones de forma dinámica, con mejoras significativas en seguridad, accesibilidad y compatibilidad móvil.


        **Novedades principales para integradores:**

        - **Multi-organización en tiempo de ejecución:** El wallet adapta automáticamente su configuración, apariencia y conexiones según la organización, sin necesidad de despliegues separados.

        - **Experiencia iOS mejorada:** Proceso de instalación como PWA optimizado específicamente para Safari en iOS, con compatibilidad mejorada para cámara y deep-links.

        - **Accesibilidad WCAG 2.1 AA:** Se han incorporado mejoras de accesibilidad visual y de uso con lectores de pantalla.

        - **Flujos de presentación y emisión más fiables:** Mejoras en los flujos OID4VP y OID4VCI tanto en mismo dispositivo como en proximidad. El parser de SD-JWT ha sido reescrito conforme al RFC 9901 más reciente.

        - **Seguridad criptográfica reforzada:** Derivación de claves maestras mediante PRF y uso de Web Crypto API para todas las operaciones sensibles.

        - **Estabilidad multi-pestaña:** Se ha implementado un mecanismo para evitar conflictos cuando el wallet está abierto en varias pestañas simultáneamente.

        - **Actualizaciones automáticas:** El Service Worker se actualiza automáticamente para garantizar que los usuarios siempre dispongan de la versión más reciente.

        **Novedades desde mayo de 2026 (3.8 – 3.22):**

        - **Alta con invitación:** Un sistema autorizado por la organización puede entregar al usuario una dirección de alta personal, normalmente como código QR. Si el usuario no la esperaba, puede indicar que no ha sido él.

        - **Alta restringida:** Una organización puede cerrar el alta libre en el wallet y remitir a los usuarios a su propia página de registro.

        - **Acceso con passkey verificada por el servicio:** En las organizaciones con wallet en servidor, cada registro y cada inicio de sesión con passkey los comprueba el servicio, y la sesión queda ligada a esa passkey.

        - **La clave del titular no sale del dispositivo:** Con la custodia mediante passkey, la clave se deriva en el dispositivo cada vez que se firma, y antes de presentar se comprueba que coincide con la de la credencial.

        - **Historial de actividad:** Consulta de emisiones, presentaciones y borrados con filtros y detalle de cada evento, exportación a CSV y, con el wallet en servidor, sincronización entre dispositivos.

        - **Dispositivos conectados:** Nombre editable al registrar el dispositivo, revocación de dispositivos y cierre de sus sesiones.

        - **Lista de credenciales siempre al día:** Sincronización bajo demanda, hora de la última actualización, filtros por tipo, emisor y estado, y aviso cuando no se puede comprobar el estado de una credencial.

        - **Nueva interfaz:** Rediseño de las credenciales, el acceso y el menú; el escáner pasa a su propia pestaña y los ajustes se agrupan en una sola pantalla.

        - **Más idiomas:** Traducción automática de la interfaz a idiomas no incluidos de serie, y los poderes de cada credencial se muestran en el idioma del wallet.

        - **Sección "Acerca de":** Versión, canales de soporte, documentos legales y licencias de código abierto.

        - **Mejor escaneo e instalación:** El escáner lee los QR a más distancia, hay guía de instalación para Safari en macOS y una opción "Instalar" en Ajustes.

        - **Datos de visualización desde el emisor:** La apariencia de cada credencial se toma de los metadatos del emisor, sin catálogo incorporado en el wallet, y se reconoce el PID europeo.

        - **Más seguridad al presentar:** Si no se puede consultar el estado de revocación, la credencial ya no se da por válida, y no se ofrecen credenciales sin el poder que exige el verificador.

    === "v.2"

        **Consolidación de capacidades criptográficas y personalización**

        **Novedades principales:**

        - Operaciones criptográficas integradas mediante Web Crypto API e IndexedDB.
        - Soporte para generación local de firmas (opcional).
        - Branding dinámico configurable: logos, colores y favicons por organización.
        - Mejoras en los flujos de introducción de PIN, navegación y selección de cámara.
        - Gestión mejorada del ciclo de vida de credenciales y mandatos.

    === "v.1"

        **Funcionalidades base del wallet**

        **Funcionalidades iniciales:**

        - Login, registro y cierre de sesión de usuarios.
        - Gestión de identidad descentralizada (DIDs) y credenciales verificables.
        - Escaneo de QR y comunicación en tiempo real.
        - Integración inicial con EBSI.
        - Primeros flujos OIDC y autenticación basada en wallet.

---

??? "Business Wallet"
    === "v.2"

        **Acceso con passkey y claves bajo control del titular**

        La serie v.2 renueva el registro y el acceso al wallet en servidor con passkeys verificadas por el servicio, y deja la clave del titular bajo su control.

        **Novedades principales para integradores:**

        - **Registro y acceso con passkey verificada:** El servicio actúa como parte confiante WebAuthn: el usuario confirma su correo con un código y registra una passkey, que el servicio verifica en cada acceso. La sesión queda ligada a esa passkey y se avisa por correo cuando se añade una nueva. Todos los usuarios deben registrarse de nuevo al actualizar a esta versión.

        - **Custodia de la clave con passkey:** La clave del titular se deriva en su dispositivo; el servicio solo guarda los datos públicos necesarios y comprueba que la clave coincide al guardar cada credencial.

        - **Ciclo de vida más simple:** Las credenciales pasan de válidas a revocadas o caducadas, estados definitivos; desaparece el estado suspendido, y las credenciales caducadas que quedan huérfanas se eliminan cada día.

        - **Historial de actividad en el servidor:** El historial se guarda y sincroniza entre los dispositivos del usuario.

        - **Seguridad reforzada:** Errores en formato estándar (RFC 9457), orígenes permitidos por organización y límites de peticiones por IP que se aplican correctamente detrás del proxy y se comparten entre instancias.

        - **Auditoría de accesos y claves:** Cada paso del registro, del acceso y de la gestión de claves queda registrado, sin incluir nunca material criptográfico.

        - **Alta con invitación y alta restringida (2.3.0):** El servicio admite el alta mediante una invitación personal y permite a cada organización cerrar el alta libre.

    === "v.1"

        **Backend empresarial multi-organización**

        La rama v.1 construyó el backend del Enterprise Business Wallet desde cero, con foco en seguridad empresarial y soporte multi-organización.

        **Novedades principales para integradores:**

        - **Arquitectura reactiva y preparada para la nube:** Backend construido sobre Java 25, Spring Boot y WebFlux, con soporte nativo para despliegues en AWS.

        - **Multi-organización con aislamiento completo:** Cada organización dispone de su propio espacio de datos, con migraciones automáticas al incorporar nuevas organizaciones. Alineado con el mismo modelo que el Emisor.

        - **Autenticación empresarial segura:** Acceso mediante OTP por correo electrónico, tokens JWT con rotación automática, detección de reutilización de tokens y gestión de passkeys.

        - **Protección contra abusos:** Limitación de peticiones por IP y por cuenta de correo, además de cabeceras de seguridad HTTP.

        - **Almacenamiento cifrado de credenciales:** Las credenciales del wallet se almacenan cifradas con AES-256-GCM. Se gestiona su ciclo de vida completo (válida, suspendida, revocada, expirada) con auditoría trazable.

        - **Observabilidad integrada:** Endpoints de salud normalizados, trazabilidad distribuida (OTLP) y métricas Prometheus, alineados con el resto de componentes de la plataforma.

---

## Documentación

??? "Knowledge Base"
    === "2026-11"
        **Guía de SSO entre aplicaciones, paso a paso**

        - La guía de [SSO entre aplicaciones](../developers/guides/sso-multi-app.md) se reorganiza en pasos: activar el SSO (con la lista de datos que hay que enviar), lanzar el login, autorizar con los poderes del token y cerrar sesión.
        - Nuevo paso **Autorizar con los poderes del token**: dónde llega el claim `power`, cómo se lee y qué debe comprobar tu aplicación. El Verifier autentica, pero cada aplicación decide quién entra.
        - Revisada contra el Verifier 3.4.1: scope del ejemplo, `sid` como dato secreto, casos en los que el aviso de logout no llega, sesión sustituida tras un login nuevo y causas de `login_required` y `access_denied`.
        - Se retira la guía de administración Verifier — Single Sign-On: el catálogo de aplicaciones y la duración de la sesión los gestiona el equipo de EUDIStack.

    === "2026-10"
        **SSO sin `prompt=none` (Verifier 3.4.0)**

        - La guía de [SSO entre aplicaciones](../developers/guides/sso-multi-app.md) refleja que el login OIDC estándar, sin `prompt`, ya reutiliza la sesión SSO: `prompt=none` pasa a ser una comprobación opcional.
        - Nueva tabla de comportamiento según `prompt`, cómo forzar una autenticación nueva (`prompt=login`, `max_age`) y el error `invalid_request` para parámetros mal formados.
        - Las respuestas en el `redirect_uri` llevan `iss` (RFC 9207) y, en los errores, `error_description`; documentado también en la guía [A. Login en tu aplicación](../developers/verifier/login-app.md).

        **Guía de SSO entre aplicaciones: terceros y cierre de sesión**

        - La guía de [SSO entre aplicaciones](../developers/guides/sso-multi-app.md) cubre ahora también las aplicaciones de terceros integradas con el Verifier del tenant, e incluye una tabla de requisitos.
        - Nuevo apartado de **cierre de sesión (Single Logout)**: logout iniciado desde tu aplicación (`/verifier/oidc/logout`) y aviso de logout entre aplicaciones (OIDC Back-Channel Logout), con qué ocurre si tu aplicación no escucha ese aviso.
        - Se aclara que **todas** las aplicaciones deben pedir primero el login silencioso (`prompt=none`), y que debe hacerse con una redirección de página completa, no en un iframe.
        - Guía reorganizada y sin pestañas, para que se lea completa también en PDF.

    === "2026-09"
        **Guías de SSO entre aplicaciones del mismo tenant**

        - Nueva guía para desarrolladores: [SSO entre aplicaciones](../developers/guides/sso-multi-app.md), cómo integrar la reutilización silenciosa de sesión (`prompt=none`) entre varias aplicaciones de un mismo tenant.
        - Nueva guía de administración Verifier — Single Sign-On, gestión del catálogo de aplicaciones elegibles y de la duración de sesión (retirada en 2026-11).

    === "2026-07"
        **Fix de actualización de URL de EUDIStack Sandbox**
        - Se ha actualizado el dominio de Sandbox a sandbox.stg.eudistack.net (se seguía usando el dominio antiguo, sandbox-stg.eudistack.net)

        **Guías disponibles en inglés**

        - Las guías de usuario (Wallet EUDIW y Business Wallet) y las guías de administrador (Portal Issuer) están ahora completamente disponibles en inglés, además de en castellano.
