# WS_RP_SM_PrivacyMechanisms_018

## Objective

Verify that, for a Digital Credentials API request limited to one issuing authority, the Verifier receives no OpenID4VP protocol error, no Presentation, and no indication that the End-User holds a Credential from that authority, before the End-User has consented.

## References

- [CIR 2024/2982 amended] Article 3(9)(b), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] sections 5, 5.2
- [OpenID4VP] sections 6.1.1.1, 15.9, 15.9.2, appendix A

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via the W3C Digital Credentials API or equivalent platform API
Same-device flow

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. The Wallet holds 'default_credential_A' from one issuing authority.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends, over the DC API, a signed Authorization Request with `response_mode` `dc_api.jwt`. Its DCQL `trusted_authorities` entry has `type` `aki` and a single `values` entry. That value is the base64url-encoded Authority Key Identifier from the X.509 certificate chain of the held 'default_credential_A', as defined in [OpenID4VP] section 6.1.1.1.
2. The platform invokes the Wallet.
3. The tester does not consent in the Wallet.

## Expected results

1. The platform accepts the Authorization Request containing the specified authority restriction.
2. After the platform invokes the Wallet, and before the End-User acts, the Verifier receives no Authorization Response.
3. The Verifier receives no OpenID4VP protocol error and no Presentation, and receives nothing that shows the End-User holds a Credential from that authority. The flow may wait, or end on the Wallet or the platform, as long as no protocol error is sent.

## Comments

Human and tool test. Any consent screen is checked on the Wallet or platform UI. The Verifier checks that no protocol output is sent. If the platform requires consent before invoking the Wallet, this no-consent run cannot be exercised; that is not a Wallet failure.

This case tests a recommendation: [OpenID4VP] section 15.9.2 states that a Wallet SHOULD NOT return any OpenID4VP protocol errors before obtaining End-User consent when processing a request containing issuer selection. A Wallet that returns a protocol error without the consent of the End-User deviates from that recommendation.

That the Authority Key Identifier is requested with the `aki` type is read in the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) - Trusted Authorities Query type in clause 6.3.2.2, requirement OIDFVP-HAIP-COMMON-REQ-RO-17" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/672).

TODO: This test requires a visual manual check and should be included in the test book (https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/issues/97).
