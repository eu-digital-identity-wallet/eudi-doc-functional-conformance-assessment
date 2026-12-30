# WS_RP_SM_PrivacyMechanisms_014

## Objective

Verify that the Wallet obtains explicit consent from the End-User before it returns an error to the Verifier, and that any error does not reveal Credential data.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] sections 15.1, 15.9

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
2. The Wallet does not hold a Credential that satisfies the Verifier's request.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. The Authorization Request is a signed Request Object served at a `request_uri`, with `response_mode` `direct_post.jwt`.

## Test Scenario

1. The Verifier sends a valid Authorization Request with a DCQL query for a Credential type that none of the Credentials held by the Wallet has.
2. The tester observes the Wallet before responding to any prompt.
3. The tester then responds to the prompt, if one is shown.

## Expected results

1. The Verifier receives no error before the End-User has given explicit consent.
2. Either the End-User consents and only then may the Verifier receive an error, or the Verifier receives no error at all.
3. Any error returned to the Verifier does not include claim values or other data from Credentials held by the Wallet.

## Comments

Human and tool test. The consent screen is a visual check. Any error returned to the Verifier is checked there. An on-screen error is not a fail.

This case tests two recommendations: [OpenID4VP] section 15.1 states that Wallets SHOULD obtain explicit, informed consent from the End-User before returning an error, and section 15.9 that error responses SHOULD avoid sensitive or detailed contextual information that could be used to infer the End-User's data. A Wallet that returns an error before the End-User has consented, or an error that carries data of a held Credential, deviates from them.

TODO: This test requires a visual manual check and should be included in the test book (https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/issues/97).
