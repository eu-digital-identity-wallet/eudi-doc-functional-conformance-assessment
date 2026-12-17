# WS_RP_IA_ProtocolFlow_001

## Objective

Verify that when the Wallet receives a Request Object via the Request URI flow, it extracts the set of Authorization Request parameters from the Request Object and uses them for further processing.

## References

- [CIR 2024/2982 amended] Article 3(3), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [OpenID4VP] section 5.10.1
- [HAIP] section 5.1
- [RFC9101] section 5, 6.3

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

1. Verifier sends an Authorization Request with a `request_uri`, `request_uri_method=post` and, in addition, a `dcql_query` parameter requesting 'default_credential_B'.
2. The Wallet POSTs to the `request_uri`. The Verifier responds with a Request Object containing these parameters: `client_id`, `response_uri`, a `nonce` with the value `"n-0S6_WzA2Mj"`, and a `dcql_query` requesting 'default_credential_A'.

## Expected results

1. The Wallet sends a POST request to the `request_uri` and receives the Request Object.
2. The Wallet returns an Authorization Response with a `vp_token` that presents 'default_credential_A' and does not present 'default_credential_B'.
