# WS_RP_SM_PrivacyMechanisms_021

## Objective

Verify that the HTTP POST the Wallet sends to the Verifier's `response_uri` does not use headers that identify the Wallet software.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] sections 15.6, 15.8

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

1. The Verifier sends the valid Authorization Request. Consent is completed so that the Wallet releases the HTTP POST to the `response_uri`.
2. The captured request headers are verified.

## Expected results

1. The Verifier receives the Authorization Response POST, and its headers are available for inspection.
2. The headers do not identify the Wallet software, such as through a library name, version, or product `User-Agent`.

## Comments

Tool test. Consent is setup only. The body may contain the presentation. Identifiers of the End-User, their device, or a Credential are out of scope.

This case tests a recommendation: [OpenID4VP] section 15.8 states that Wallets SHOULD avoid sending any additional HTTP headers identifying the software used for the request when sending to the `response_uri`, and section 15.6 that a Wallet SHOULD limit unintended additional information being disclosed through the Response URI. A Wallet whose request headers identify its software deviates from that recommendation.
