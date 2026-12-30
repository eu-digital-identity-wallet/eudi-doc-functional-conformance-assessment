# WS_RP_IA_MainInteraction_064

## Objective

Verify that, in the same-device presentation flow, a Wallet that sends an Authorization Error Response to the `response_uri` navigates the user agent to the absolute `redirect_uri` returned by the Verifier.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [OpenID4VP] section 8.2, 8.5
- [HAIP] section 5.1
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects
Encrypted response ('direct_post.jwt')

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged in a same-device presentation flow, and a presentation using OpenID4VP has been initiated with `response_mode=direct_post.jwt` and an absolute `response_uri`.

## Test Scenario

1. The tester simulates the End-User declining consent.
2. Where the Wallet posts an Authorization Error Response to the `response_uri`, the Verifier's Response URI replies with HTTP 200, `Content-Type: application/json`, and a JSON body containing a `redirect_uri`.

## Expected results

1. The Wallet either posts an Authorization Error Response to the `response_uri` or discontinues the interaction without a response to the Verifier.
2. Where the Wallet posted an Authorization Error Response, it navigates the user agent to the `redirect_uri` returned by the Verifier.

## Comments

That a Wallet can cancel the flow in place of returning an error response is stated for every flow in OpenID4VP 1.1 (Editor's draft), section 15.9. `WS_RP_MS_ProtocolMessages_148` accepts both outcomes when the End-User declines consent; result 2 of this test case applies to a Wallet that returns the error response.
