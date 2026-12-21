# WS_RP_SM_RpIntegrity_026

## Objective

Verify that if X.509 certificate signing the request is self-signed, the Wallet does not process the request and sends no response to the Verifier.

## References

- [CIR 2024/2982 amended] Article 3(1), 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] section 5.9.3
- [RFC7515] section 4.1.6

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

1. The Verifier sends a cryptographically signed presentation request where X.509 certificate utilized to sign the Request Object is self-signed and not traceable to a trusted Certificate Authority.
2. The Wallet processes the incoming request.

## Expected results

1. The Wallet rejects the request, does not complete the presentation flow, and ensures no presentation data or `vp_token` is transmitted to the Verifier.
2. The Wallet aborts the presentation interaction without sending a response to the Verifier (also no error response), and informs the user the Relying Party could not be authenticated, if applicable.

## Comments

- A self-signed certificate does not chain to a trust anchor of the Wallet, so it fails the validation that [RFC7515] section 4.1.6 requires, and the Wallet cannot validate the signature of the Request Object. That the Wallet then ends the processing and returns no response to the Relying Party, also no error response, follows the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) - Response of a Wallet Unit to a Request Object whose signature it cannot validate, clause 6.4" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/706). The erratum does not cover requests over the Digital Credentials API.
