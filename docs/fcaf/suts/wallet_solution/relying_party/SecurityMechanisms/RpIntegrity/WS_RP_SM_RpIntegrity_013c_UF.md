# WS_RP_SM_RpIntegrity_013c_UF

## Objective

Verify that the Wallet does not process a signed Request Object, when using OpenID4VP presentation via redirects and Request Object by reference, if the request is signed using an algorithm that the Wallet does not support.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-23
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-02
- [ETSI TS 119 472-2] section 6.4.2 OIDFVP-HAIP-REDIRECTS_RO-01
- [ETSI TS 119 472-2] section 6.4.2 OIDFVP-HAIP-REDIRECTS_RO-02
- [HAIP] section 5.1
- [OpenID4VP] section 5, 5.9.3
- [RFC9101] section 6.2

## Profile applicability

Wallet does not support `PS384` (RSASSA-PSS using SHA-384 and MGF1 with SHA-384) for validating signed presentation requests.

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via Redirects

## Preconditions

1. Wallet is set to 'default_configuration_1'
2. Wallet trusts the CA issuing a Relying Party's WRPAC (i.e. through the EUDI trust lists).
3. Wallet and Verifier are engaged, and a presentation using redirects and Request Object by reference has been triggered.

## Test Scenario

1. Verifier sends a Request Object to the Wallet upon Wallet requesting the Request Object. The Request Object:
    1. Contains all required parameters with valid values to request 'default_credential_A'.
    2. Is signed using the private key corresponding the Verifier's WRPAC.
    3. Is signed using the `PS384` algorithm.
    4. Is in JAR format, which is also a JWT.
    5. Has a signature of which the signature value is valid.

## Expected results

1. Wallet aborts the presentation interaction without sending a response to the Verifier (also no error response), and informs the user the Relying Party could not be authenticated, if applicable.

## Comments

- [RFC9101] section 6.2 names the error code `invalid_request_object` for this condition. The Wallet does not return it to the Verifier here: it cannot establish that the Request Object is authentic, and it does not know the Verifier's response endpoint from another source, so it has no trusted endpoint for an error response. That the Wallet returns no response to the Relying Party in this case, also no error response, follows the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) - Response of a Wallet Unit to a Request Object whose signature it cannot validate, clause 6.4" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/706).
