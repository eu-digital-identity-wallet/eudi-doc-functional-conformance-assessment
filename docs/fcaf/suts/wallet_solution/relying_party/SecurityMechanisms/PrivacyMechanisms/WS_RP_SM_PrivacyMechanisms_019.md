# WS_RP_SM_PrivacyMechanisms_019

## Objective

Verify that the Wallet does not retrieve an unfamiliar URL supplied in the Verifier's Authorization Request.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] sections 6.1.1.2, 15.10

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
2. The URL `https://untrusted.example/lotl` is under the tester's control and is not a trust anchor, trusted list, or other URL the Wallet is configured to use.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. The Authorization Request is a signed Request Object served at a `request_uri`, with `response_mode` `direct_post.jwt`.

## Test Scenario

1. The Verifier sends an Authorization Request whose DCQL `trusted_authorities` entry has `type` `etsi_tl` and `values` containing `https://untrusted.example/lotl`, and the Wallet processes the request.

## Expected results

1. No HTTP request arrives at `https://untrusted.example/lotl`.

## Comments

Tool test. A fetch of the `request_uri` is not a fail. Only requests that arrive at that URL are in scope.

This case tests a recommendation: [OpenID4VP] section 15.10 states that Wallets SHOULD NOT access URLs included in a request from the Verifier if those URLs are unfamiliar or hosted by untrusted third parties. A Wallet that retrieves the URL deviates from that recommendation. No text of the EUDI profile requires a Wallet to support the `etsi_tl` type; the result holds for a Wallet with and without that support.
