# WS_RP_UC_Presentation_004

## Objective

Verify that when an Authorization Request is rendered on Device A using a DC API browser based invocation, the Wallet on Device B is able to receive and process the request.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-SUPPORT-02
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5.2
- [OpenID4VP] section A

## Profile applicability

Wallet supports cross-device presentation flows through the W3C Digital Credentials API or an equivalent platform API.

## EUDI-wallet relevancy

EUDI_generic | EUDI_optional

## Technology

Presentation using OpenID4VP
Presentation via the W3C Digital Credentials API or equivalent platform API

## Preconditions

1. Wallet is set to `default_configuration_1`.

## Test Scenario

1. Engage Wallet-Verifier interaction on Device A (Verifier device), which renders the Authorization Request using the W3C Digital Credentials API cross-device invocation mechanism (Appendix A of [OpenID4VP]).
2. User transfers the Authorization Request from Device A to Device B (Wallet device) using the API-mediated cross-device mechanism.
3. The Wallet on Device B is invoked and receives the Authorization Request.
4. Wallet processes the request and performs the presentation flow on Device B.

## Expected results

1. Authorization Request is successfully rendered on Device A using the W3C Digital Credentials API cross-device mechanism.
2. The request is successfully transferred to Device B.
3. The Wallet on Device B is invoked and receives the Authorization Request.
4. Wallet completes the presentation flow on Device B and returns the Authorization Response to the Verifier.
