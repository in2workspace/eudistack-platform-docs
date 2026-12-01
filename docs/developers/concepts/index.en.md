# Concepts

This section covers the protocols and patterns that underpin EUDIStack. It is not a digital identity course — it is the minimum foundation you need to integrate correctly.

!!! info "You do not integrate with the wallet"
    The holder's wallet talks to the Issuer through OID4VCI and to the Verifier through OID4VP. Your system integrates only with the Issuer and the Verifier.

<div class="grid cards" markdown>

-   :material-cloud-upload: [**OID4VCI**](oid4vci.en.md)

    OpenID for Verifiable Credential Issuance. How a credential is issued to the wallet.

-   :material-cloud-download: [**OID4VP**](oid4vp.en.md)

    OpenID for Verifiable Presentations. How the wallet presents credentials to a verifier.

-   :material-file-key: [**SD-JWT VC**](sd-jwt-vc.en.md)

    Selective Disclosure JWT — the default credential format used by EUDIStack.

-   :material-key-variant: [**DPoP & PKCE**](dpop-pkce.en.md)

    How token possession is proved and code exchange is protected.

-   :material-domain: [**Multi-tenant**](multi-tenant.en.md)

    How each customer is isolated in EUDIStack and what that means for your integration.

</div>

