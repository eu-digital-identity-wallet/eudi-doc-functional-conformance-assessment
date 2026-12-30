# WS_RP_SM_PrivacyMechanisms_013

## Objective

Verify that the Wallet obtains explicit, informed consent from the End-User before it releases a Presentation to the Verifier.

## References

- [CIR 2024/2982 amended] Article 3(5), 3(6), 3(9)(b), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] section 15.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects
Same-device flow

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
3. The Authorization Request is a signed Request Object served at a `request_uri`, with `response_mode` `direct_post.jwt`.

## Test Scenario

1. The Verifier sends an Authorization Request for 'default_credential_A', naming the claims to be shared.
2. The tester does not consent.
3. The tester repeats the request and consents.

## Expected results

1. Before anything is released, the Wallet asks the End-User for an explicit consent decision. The screen identifies the Verifier and shows 'default_credential_A' and the claims that would be shared.
2. While the tester does not consent, the Verifier receives no Presentation.
3. After the tester consents, the Verifier receives the Presentation.

## Comments

Human and tool test. The consent screen is a visual check. Whether a Presentation arrives is checked at the Verifier.

TODO: This test requires a visual manual check and should be included in the test book (https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/issues/97).
