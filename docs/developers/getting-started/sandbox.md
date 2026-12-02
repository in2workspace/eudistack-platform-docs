# Sandbox

El **sandbox** es un tenant de pruebas, `sandbox`, en el entorno `stg`. Sirve para probar tu integración con datos sintéticos antes de pasar a tu tenant de producción.

## Qué incluye

- Emisor, Verifier y wallet web operativos.
- Los tipos de atestación genéricos de EUDIStack. Ver el [catálogo de tipos](../issuer/catalog.md).
- Sin SLA: está pensado solo para desarrollo. Los datos pueden borrarse.

## Direcciones

| Servicio | Dirección |
|---|---|
| Emisor | `https://sandbox.stg.eudistack.net/issuer` |
| Verifier | `https://sandbox.stg.eudistack.net/verifier` |
| Wallet web | `https://sandbox.stg.eudistack.net/wallet` |
| Metadatos del Emisor | `https://sandbox.stg.eudistack.net/.well-known/openid-credential-issuer/issuer` |

## Cómo obtener acceso

El acceso se da a cada sistema con una credencial de máquina del tenant `sandbox`:

- **Para emitir, consultar o revocar**: sigue [Preparar el acceso](../issuer/access.md). Nos envías tu clave pública y los datos de tu organización, y te devolvemos tu credencial de máquina.
- **Para iniciar sesión con una credencial (OIDC)**: tu aplicación se da de alta como cliente del Verifier. Ver [el alta como cliente](../verifier/index.md#el-alta-como-cliente-caminos-a-y-b).

Escribe a [support@eudistack.net](mailto:support@eudistack.net) e indica tu organización, tu caso de uso y qué quieres integrar.

## Próximos pasos

- [Integrar con el Emisor](../issuer/index.md)
- [Inicio rápido: tu primera emisión](../issuer/quickstart.md)
