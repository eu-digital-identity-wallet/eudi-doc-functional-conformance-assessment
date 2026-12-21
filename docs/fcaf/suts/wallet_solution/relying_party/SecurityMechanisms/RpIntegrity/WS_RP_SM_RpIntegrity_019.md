# WS_RP_SM_RpIntegrity_019

## Objective

Verify that when the Wallet receives a Request Object using the `x509_hash` Client Identifier Prefix where the X.509 trust chain leads to an untrusted root, the Wallet rejects the request.

## References

- [CIR 2024/2982 amended] Article 3(1), 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-23
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-02
- [ETSI TS 119 472-2] section 6.4.2 OIDFVP-HAIP-REDIRECTS_RO-01
- [ETSI TS 119 472-2] section 6.4.2 OIDFVP-HAIP-REDIRECTS_RO-02
- [HAIP] section 5
- [OpenID4VP] section 5.9.3
- [RFC7515] section 4.1.6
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
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends a signed Request Object using `x509_hash` prefix that requests 'default_credential_A' and is valid, except that the certificate chain in `x5c` leads to the untrusted CA and not to the access certificate CA.

## Expected results

1. Wallet aborts the presentation interaction without sending a response to the Verifier (also no error response), and informs the user the Relying Party could not be authenticated, if applicable.

## Comments

Because the Verifier could not be authenticated (failed trust chain validation), the Wallet does not return an error to it; the End-user is informed that the request could not be verified. A certificate chain that does not lead to a trust anchor of the Wallet fails the validation that [RFC7515] section 4.1.6 requires, so the Wallet cannot validate the signature of the Request Object. That it then ends the processing and returns no response to the Relying Party, also no error response, follows the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) - Response of a Wallet Unit to a Request Object whose signature it cannot validate, clause 6.4" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/706).
