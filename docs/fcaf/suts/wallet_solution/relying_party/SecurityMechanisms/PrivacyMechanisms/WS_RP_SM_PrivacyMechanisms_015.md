# WS_RP_SM_PrivacyMechanisms_015

## Objective

Verify that transaction history and other data stored in the Wallet are not available to anyone other than the End-User, unless the End-User has consented or another legal basis applies.

## References

- [CIR 2024/2979 amended] Article 3(1), 9(3)
- [OpenID4VP] section 15.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. A completed presentation of 'default_credential_A' is recorded in the Wallet.

## Test Scenario

1. The Wallet is locked. A person who has not authenticated as the End-User attempts to view transaction history and stored presentation data.

## Expected results

1. That person cannot view the transaction history or the stored presentation data.

## Comments

Human test. The check is what an unauthenticated person can see in the Wallet UI.

TODO: This test requires a visual manual check and should be included in the test book (https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/issues/97).
