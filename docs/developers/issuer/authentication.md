# Autenticación M2M

Tu sistema pide un `access_token` al **Verifier de tu tenant** y lo envía en cada llamada al Emisor: `Authorization: Bearer <access_token>`. Se autentica con su credencial de máquina y su clave privada. El token dura 15 minutos.

La petición, el script de ejemplo, el SDK Java y los errores están en [M2M: tus sistemas ante el Verifier](../verifier/m2m.md).

Para obtener tu credencial de máquina, sigue [Preparar el acceso](access.md).
