# WS_RP_SM_RpIntegrity_022

## Objective

Verify that when the Wallet receives a signed Request Object via the DC API, the audience of the presentation it returns is the Origin of the Verifier prefixed by `origin:`, and not the Client Identifier.

## References

- [CIR 2024/2982 amended] Article 5(2), 5(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5.2
- [OpenID4VP] section 5.9.3
- [OpenID4VP] Appendix A.4, B.3.6

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP
Credential in SD-JWT VC format
Credential with Key Binding

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged via the DC API, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends a signed Request Object via the DC API that uses `x509_hash` and requests 'default_credential_A' in SD-JWT VC format.

## Expected results

1. Wallet returns a presentation of 'default_credential_A' through the DC API; the `aud` claim of its Key Binding JWT is the Origin of the Verifier prefixed by `origin:` (for example `origin:https://verifier.example.com`), and not the Client Identifier of the request.
