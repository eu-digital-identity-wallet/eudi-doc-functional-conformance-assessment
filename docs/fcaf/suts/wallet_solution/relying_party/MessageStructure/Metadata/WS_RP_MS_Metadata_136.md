# WS_RP_MS_Metadata_136

## Objective

Verify that when the Wallet uses a Client Identifier Prefix that permits signed Request Objects, the Wallet lists supported Request Object signing algorithms in the `request_object_signing_alg_values_supported` parameter of `wallet_metadata`.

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

1. The Verifier sends an Authorization Request containing a `request_uri` parameter, a `request_uri_method` parameter with the value `post`, and a `client_id` parameter using the Client Identifier Prefix `x509_hash`, which permits signed Request Objects.

## Expected results

1. The Wallet sends an HTTP POST request to the `request_uri` containing a `wallet_metadata` parameter that includes `request_object_signing_alg_values_supported` with one or more values.

## Comments

This case tests a recommendation: [OpenID4VP] section 5.10 states that, if the Client Identifier Prefix permits signed Request Objects, the Wallet SHOULD list supported cryptographic algorithms for securing the Request Object through the `request_object_signing_alg_values_supported` parameter. A Wallet that does not send the parameter deviates from that recommendation.
