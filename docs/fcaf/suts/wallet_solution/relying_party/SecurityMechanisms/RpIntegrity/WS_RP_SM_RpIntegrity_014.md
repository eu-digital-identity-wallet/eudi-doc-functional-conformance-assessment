# WS_RP_SM_RpIntegrity_014

## Objective

Verify that the Wallet does not process a signed Request Object, when using OpenID4VP presentation via redirects and Request Object by reference, if the Request Object does not carry the `x5c` header parameter.

## References

- [CIR 2024/2982 amended] Article 3(1), 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-01
- [ETSI TS 119 472-2] section 6.4.2 OIDFVP-HAIP-REDIRECTS_RO-01
- [HAIP] section 5
- [OpenID4VP] section 5.9.3
- [RFC9101] section 6.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using redirects and Request Object by reference has been triggered.

## Test Scenario

1. Verifier sends a Request Object to the Wallet upon Wallet requesting the Request Object. The Request Object:
    1. Contains all required parameters with valid values to request 'default_credential_A'.
    2. Uses the `x509_hash` Client Identifier Prefix with the hash of the Verifier's WRPAC.
    3. Is signed using the private key corresponding the Verifier's WRPAC, with the `ES256` algorithm.
    4. Has no `x5c` header parameter.

## Expected results

1. Wallet aborts the presentation interaction without sending a response to the Verifier (also no error response), and informs the user the Relying Party could not be authenticated, if applicable.

## Comments

- Without the `x5c` header parameter the Wallet has no certificate with which it could validate the signature of the Request Object, so it cannot validate the signature. That the Wallet then ends the processing and returns no response to the Relying Party, also no error response, follows the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) - Response of a Wallet Unit to a Request Object whose signature it cannot validate, clause 6.4" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/706).
