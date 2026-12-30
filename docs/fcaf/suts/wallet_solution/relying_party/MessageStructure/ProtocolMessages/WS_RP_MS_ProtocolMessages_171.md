# WS_RP_MS_ProtocolMessages_171

## Objective

Verify that when the Verifier sets `response_mode` parameter `dc_api.jwt` for encrypted responses and protocol `openid4vp-v1-multisigned` in signed OpenID4VP request via DC API mediation, the Wallet returns an encrypted Authorization Response `encrypted JWT` (JWE) over the DC API for JWS JSON Serialization.

## References

- [CIR 2024/2982 amended] Article 5(1), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5.2
- [OpenID4VP] section 8.3
- [OpenID4VP] Appendix A.1, A.2, A.3.2, A.3.2.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP
Credential in SD-JWT VC format

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged via the DC API, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. Verifier submits the OpenID4VP request via DC API mediation with a multi-signed Request (JWS JSON Serialization with one signature object) that:
    1. uses the exchange protocol value `openid4vp-v1-multisigned`.
    2. sets `response_mode` to `dc_api.jwt`.
    3. does include the `client_id` parameter in the protected header of the signature object and not in the payload.
    4. includes `expected_origins` containing the actual Origin of the request.
    5. contains a `dcql_query` with one Credential Query: `id` `cred_a`, `format` `dc+sd-jwt`, matching 'default_credential_A'.
    6. provides the Verifier's encryption key in `client_metadata`.

## Expected results

1. The Wallet returns an encrypted Authorization Response `encrypted JWT`(a JWE in the `response` parameter) that, after decryption, contains a `vp_token` presenting 'default_credential_A' under `cred_a`.
