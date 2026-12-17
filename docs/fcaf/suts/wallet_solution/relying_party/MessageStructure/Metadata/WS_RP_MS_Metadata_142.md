# WS_RP_MS_Metadata_142

## Objective

Verify that when the Wallet requires an encrypted Authorization Response, it advertises the supported response-encryption algorithms via `authorization_encryption_alg_values_supported` and `authorization_encryption_enc_values_supported` in its `wallet_metadata` POST request.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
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
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request with `request_uri` and `request_uri_method` = `post`.
2. The Wallet POSTs to the `request_uri` with its `wallet_metadata`.

## Expected results

1. The Verifier's Request URI endpoint receives an HTTP POST from the Wallet.
2. The `wallet_metadata` in that POST includes `authorization_encryption_alg_values_supported` and `authorization_encryption_enc_values_supported`.

## Comments

This case tests a recommendation: [OpenID4VP] section 5.10 states that a Wallet that requires an encrypted Authorization Response SHOULD specify supported encryption algorithms using the `authorization_encryption_alg_values_supported` and `authorization_encryption_enc_values_supported` parameters. Under [HAIP] section 5.1 every response in the presentation flow via Redirects is encrypted, so the recommendation applies to every Wallet that supports the Request URI Method `post`. A Wallet that does not send the two parameters deviates from that recommendation.
