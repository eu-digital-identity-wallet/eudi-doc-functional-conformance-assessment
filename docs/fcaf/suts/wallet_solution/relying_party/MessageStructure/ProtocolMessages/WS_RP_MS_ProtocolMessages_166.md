# WS_RP_MS_ProtocolMessages_166

## Objective

Verify that the Wallet returns an error if the format of the exchange protocol value used in DC API request `openid4vp-v1-multisigned` but the Verifier is using `unsigned` OpenID4VP Request.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5.2
- [OpenID4VP] section 8.5
- [OpenID4VP] Appendix A.1, A.3.1, A.3.2.2
- [RFC6749] sections 4.1.1, 4.1.2.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'
3. Wallet and Verifier are engaged via the DC API, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends a `unsigned` OpenID4VP Request with `response_mode`= `dc_api.jwt` and protocol: `openid4vp-v1-multisigned`.

## Expected results

1. The Wallet returns an error (e.g. `invalid_request`) or discontinues the interaction.

## Comments

If protocol `openid4vp-v1-multisigned` is used, the Verifier is mandatory to use `signed` OpenID4VP Request.
