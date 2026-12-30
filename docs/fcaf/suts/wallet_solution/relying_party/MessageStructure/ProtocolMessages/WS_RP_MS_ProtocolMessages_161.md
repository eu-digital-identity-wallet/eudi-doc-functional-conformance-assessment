# WS_RP_MS_ProtocolMessages_161

## Objective

Verify that the Wallet does not present a Credential if the format of the exchange protocol value used in DC API request `openid4vp-v version`-`request-type`, the `version` field is not a numeric value. The `request-type` value depends on the protocol which response is requested by Verifier.


## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5.2
- [OpenID4VP] section 8.5
- [OpenID4VP] Appendix A.1, A.3.2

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
3. End-user interacts with Verifier using a User-agent.

## Test Scenario

1. The Verifier submits a `signed` OpenID4VP Request with `response_mode`= `dc_api.jwt` and `protocol` = `openid4vp-vF`-`signed`.

## Expected results

1. The Wallet does not return a `vp_token`: it is not invoked for the request, or it returns an error (e.g. `invalid_request`) or discontinues the interaction.

## Comments

Exchange protocol value: `openid4vp-vF`-`signed` is wrongly formatted with a `version` not as numeric value `F`.
