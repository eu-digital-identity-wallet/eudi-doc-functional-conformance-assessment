# WS_RP_IA_Engagement_004

## Objective

Verify that, in a presentation flow via Redirects, the Wallet is invoked through an https URL bound to the Wallet's domain, if supported by the Wallet.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-02
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-02
- [HAIP] section 5.1
- [OpenID4VP] section 9

## Profile applicability

Wallet supports invocation through a claimed `https` URL (Universal Link or App Link).

## EUDI-wallet relevancy

EUDI_generic | EUDI_optional

## Technology

Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. The End-user is engaging with a Verifier using a User-agent.
3. The Verifier's Authorization Request contains a `request_uri` referencing a valid signed Request Object from a trusted Verifier, requesting a presentation of `default_credential_A`.

## Test Scenario

1. Verifier provides a presentation link to the User-agent that uses an https URL on the domain associated with the Wallet.
2. End-user triggers the link to be followed (e.g. clicks a button or link).

## Expected results

1. User-agent presents an option to the End-user to engage the presentation.
2. The Wallet is invoked successfully, and no browser page is presented in place of the Wallet.
