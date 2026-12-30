# WS_RP_SM_PrivacyMechanisms_016

## Objective

Verify that the Wallet makes its privacy notice readily available to the End-User.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [OpenID4VP] section 15.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. The End-User can open the Wallet UI.

## Test Scenario

1. The tester opens the Wallet and looks for the privacy notice, without completing a presentation.

## Expected results

1. The privacy notice is reachable from the Wallet UI, as text in the Wallet or as a link the tester can open, and opening it does not release a Credential.

## Comments

Human test. The check is what the tester can open in the Wallet UI.

This case tests a recommendation: [OpenID4VP] section 15.2 states that Wallets SHOULD make their privacy notices readily available to the End-User. A Wallet whose privacy notice cannot be reached from its user interface deviates from that recommendation.

TODO: This test requires a visual manual check and should be included in the test book (https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/issues/97).
