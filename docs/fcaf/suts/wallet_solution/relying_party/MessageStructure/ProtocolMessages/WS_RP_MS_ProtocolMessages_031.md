# WS_RP_MS_ProtocolMessages_031

## Objective

Verify that when the Wallet receives an Authorization Request containing a state parameter with a valid ASCII URL-safe value, it processes the request and returns the state unchanged in the Authorization Response.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5.1
- [OpenID4VP] sections 5.2, 8.1, 8.3
- [RFC6749] section 4.2.2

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
3. Wallet holds a credential that satisfies the Verifier's request.

## Test Scenario

1. The Verifier sends an Authorization Request with `response_mode=direct_post.jwt` containing a `state` parameter with a valid ASCII URL-safe value, `fcaf-state_1.~`.

## Expected results

1. Wallet returns an encrypted Authorization Response to the Verifier's `response_uri`; the decrypted `response` contains the `state` parameter unchanged, with the value `fcaf-state_1.~`, next to the `vp_token`.
