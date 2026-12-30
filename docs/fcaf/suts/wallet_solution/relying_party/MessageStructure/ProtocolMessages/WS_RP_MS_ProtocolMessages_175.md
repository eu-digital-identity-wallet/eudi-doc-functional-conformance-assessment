# WS_RP_MS_ProtocolMessages_175


## Objective

Verify that the Wallet ignores an unrecognized parameter present in a signed Authorization Request over the DC API.

## References

- [CIR 2024/2982 amended] Article 3(3), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5.2
- [OpenID4VP] Appendix A.2, A.3.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged via the DC API, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier submits a signed OpenID4VP Request over the DC API, with `response_mode` set to `dc_api.jwt`, that requests presentation of 'default_credential_A' and includes an additional, unrecognized parameter in the Request Object.

## Expected results

1. The Wallet ignores the unrecognized parameter and returns an encrypted Authorization Response that, after decryption, contains a `vp_token`.
