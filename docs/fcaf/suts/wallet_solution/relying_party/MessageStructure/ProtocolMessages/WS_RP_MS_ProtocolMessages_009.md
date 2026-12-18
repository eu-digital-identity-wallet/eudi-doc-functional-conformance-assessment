# WS_RP_MS_ProtocolMessages_009

## Objective

Verify that the Wallet successfully processes the Authorization Request when both `client_id` and iss are present, but their values differ.

## References

- [CIR 2024/2982 amended] Article 3(3), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] section 5
- [RFC9101]

## Profile applicability

None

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

1. Verifier sends an Authorization Request via redirects using a Signed Request Object by reference (`request_uri` parameter) that requests 'default_credential_A' and contains both the `client_id` claim with the Client Identifier of the Verifier AND an `iss` claim with another value (`https://other-verifier.example.org`).

## Expected results

1. Wallet ignores the `iss` claim and responds with a presentation of 'default_credential_A'.
