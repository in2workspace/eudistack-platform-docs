# M2M authentication

Your system requests an `access_token` from **your tenant's Verifier** and sends it on every call to the Issuer: `Authorization: Bearer <access_token>`. It authenticates with its machine credential and its private key. The token lasts 15 minutes.

The request, the example script, the Java SDK and the errors are in [M2M: your systems with the Verifier](../verifier/m2m.en.md).

To get your machine credential, follow [Prepare access](access.en.md).
