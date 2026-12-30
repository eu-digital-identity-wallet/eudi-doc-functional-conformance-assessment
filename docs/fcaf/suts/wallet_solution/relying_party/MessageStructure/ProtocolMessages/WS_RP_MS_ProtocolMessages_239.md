# WS_RP_MS_ProtocolMessages_239

## Objective

Verify that Wallet advertises `ES256` in `request_object_signing_alg_values_supported` within `wallet_metadata` when retrieving a Request Object using HTTP POST.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] sections 5.1, 7
- [OpenID4VP] section 5.10

## Profile applicability

Wallet supports the Request URI Method `post`.

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier provides a valid Authorization Request containing `request_uri_method=post` and a `client_id` using the Client Identifier Prefix `x509_hash`. The End-user initiates presentation.
2. The Verifier parses the received POST body, decodes `wallet_metadata`, and validates if `ES256` is included in `request_object_signing_alg_values_supported`.

## Expected results

1. The Verifier receives an HTTP POST at `request_uri`, with Content-Type: application/x-www-form-urlencoded, Accept: application/oauth-authz-req+jwt, and a UTF-8 form-encoded body.
2. The decoded `wallet_metadata` is a JSON object containing `request_object_signing_alg_values_supported` as a non-empty array of JWS algorithm-name strings that includes `ES256`.

## Comments

This case tests a recommendation: [OpenID4VP] section 5.10 states that, if the Client Identifier Prefix permits signed Request Objects, the Wallet SHOULD list supported cryptographic algorithms for securing the Request Object through the `request_object_signing_alg_values_supported` parameter. A Wallet that does not send the parameter deviates from that recommendation. [HAIP] section 7 requires every Wallet to support `ES256` for validating signed presentation requests, so the list includes it.
