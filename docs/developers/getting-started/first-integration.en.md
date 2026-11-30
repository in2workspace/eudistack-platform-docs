# Verify a presentation (OID4VP)

This guide shows how to ask a wallet to present a credential to the Verifier and how to get the result.

!!! info "To issue attestations"
    If you need to issue, query or revoke attestations, start with [Integrate with the Issuer](../issuer/index.en.md) and its [quickstart](../issuer/quickstart.en.md).

## Step 1: Start the verification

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

    > **Note:** the `session_id` value is the `{id}` used in **Option B: Polling** (`GET /verifier/oid4vp/auth-request/{id}`).

Open the wallet:

1. Scan or copy the Verifier request.
2. Select the credential to present.

## Step 2: Get the result

There are two ways to get the result.

=== "Option A: Callback"

    The Verifier sends the result to your `redirect_uri` when the wallet completes the presentation:

    ```http
    POST /oid4vp/auth-response
    Content-Type: application/x-www-form-urlencoded
    ```

    The Verifier responds with a redirect:

    ```json
    {
      "redirect_uri": "https://your-app.com/callback?code=abc&state=xyz"
    }
    ```

=== "Option B: Polling"

    Query the status of the verification by session ID with the verification status/result endpoint documented in the Verifier reference.

    Do not use `GET /verifier/oid4vp/auth-request/{id}` for this step: the wallet uses that endpoint to get the presentation request JWT, not to query the result of the verification.

    The polling response has a format similar to this one:

    ```json
    {
      "verified": true,
      "credential_type": "learcredential.employee.sd.1"
    }
    ```

## Next steps

- [Concepts: OID4VP](../concepts/oid4vp.en.md)
- [OIDC IdP: login with a credential](../guides/oidc-idp.en.md)
- [Verifier API reference](../api-reference/verifier.en.md)
