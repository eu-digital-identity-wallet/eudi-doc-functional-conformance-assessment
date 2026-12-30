# WS_RP_SM_PrivacyMechanisms_012

## Objective

Verify that a DCQL `values` mismatch does not disclose the claim value or matching outcome to the Verifier before End-User interaction.

## References

- [CIR 2024/2982 amended] Article 3(9)(b), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] sections 6.3, 6.4.1, 15.4.1

## Profile applicability

Wallet applies DCQL `values` matching.

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects
Same-device flow
Credential in SD-JWT VC format

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. The Wallet holds 'default_credential_A' in SD-JWT VC format.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. The Authorization Request is a signed Request Object served at a `request_uri`, with `response_mode` `direct_post.jwt`.

## Test Scenario

1. The Verifier sends an Authorization Request for 'default_credential_A' whose DCQL Claims Query for `attribute_B` includes a `values` constraint with one string that differs from the value of `attribute_B` in 'default_credential_A'.
2. The tester does not interact with the Wallet. For 30 seconds after the retrieval, monitor traffic received by the Verifier.

## Expected results

1. The Verifier receives the Wallet's retrieval request for the signed Request Object.
2. For those 30 seconds, the Verifier receives no Authorization Response, including no error response, and receives nothing that contains the value of `attribute_B` or states whether the `values` matched.

## Comments

Tool test. Judge only traffic the Verifier receives during the 30 seconds. A prompt, a wait, or the Wallet closing is neither required nor a fail.

This case tests a recommendation: [OpenID4VP] section 15.4.1 states that the precautions against leaking information about a claim value SHOULD include that every request, also one that cannot be answered because of a `values` mismatch, requires some form of End-User interaction before a response is sent. A Wallet that answers without End-User interaction deviates from that recommendation.
