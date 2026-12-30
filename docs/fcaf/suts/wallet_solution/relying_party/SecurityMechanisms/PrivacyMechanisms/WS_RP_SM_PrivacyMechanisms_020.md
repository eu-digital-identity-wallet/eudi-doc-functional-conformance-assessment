# WS_RP_SM_PrivacyMechanisms_020

## Objective

Verify that the Verifier cannot tell a finished DCQL `values` mismatch from a finished refusal of consent.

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
2. The Wallet holds 'default_credential_A' in SD-JWT VC format, and the tester knows the value of its `attribute_B`.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. Each Authorization Request is a signed Request Object served at a `request_uri`, with `response_mode` `direct_post.jwt`.

## Test Scenario

1. The Verifier sends an Authorization Request for 'default_credential_A' whose DCQL Claims Query for `attribute_B` includes a `values` constraint with one string that differs from the value of `attribute_B` in 'default_credential_A'. The tester completes the End-User interaction by declining.
2. The Verifier sends an Authorization Request for 'default_credential_A' whose DCQL Claims Query for `attribute_B` includes a `values` constraint with the value of `attribute_B` in 'default_credential_A'. The tester declines consent.

## Expected results

1. The finished outcome does not contain the held value of `attribute_B`, and it does not tell the Verifier that the failure was a `values` mismatch.
2. The finished outcome is the same as the outcome of step 1. It does not tell the Verifier that this run was a refusal rather than a mismatch, and it does not contain the held value of `attribute_B`.

## Comments

Tool test. Consent is setup only. Compare the two finished responses the Verifier received. What the Wallet shows the End-User is out of scope.

This case tests a recommendation: [OpenID4VP] section 15.4.1 states that the precautions against leaking information about a claim value SHOULD include that a Verifier cannot distinguish, in the response, between an End-User who did not consent and a claim value that did not match. A Wallet whose two outcomes differ deviates from that recommendation.
