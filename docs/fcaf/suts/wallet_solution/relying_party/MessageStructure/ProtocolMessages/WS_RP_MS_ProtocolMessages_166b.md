# WS_RP_MS_ProtocolMessages_166b

## Objective

Verify that when the Verifier sets `response_mode` parameter `dc_api` for unencrypted responses and protocol `openid4vp-v1-unsigned` in unsigned OpenID4VP request via DC API mediation, the Wallet does not present a Credential.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-03
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-03
- [OpenID4VP] section 8.5
- [OpenID4VP] Appendix A.1, A.2, A.3.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_specific | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. End-user interacts with Verifier using a User-agent.

## Test Scenario

1. Verifier submits the OpenID4VP request via DC API mediation with an unsigned Request that:
    1. uses the exchange protocol value `openid4vp-v1-unsigned`.
    2. sets `response_mode` to `dc_api`.
    3. does not include the `client_id` claim in the request object.
    4. contains a `dcql_query` with one Credential Query: `id` `cred_a`, `format` `dc+sd-jwt`, matching 'default_credential_A'.

## Expected results

1. The Wallet does not return a `vp_token`: it is not invoked for the request, or it returns an error (e.g. `invalid_request`) or discontinues the interaction.

## Comments

EUDI Wallet SHALL NOT support unsigned DC API Authorization Requests. The request uses the exchange protocol value that [OpenID4VP] Appendix A.1 defines for unsigned requests, `openid4vp-v1-unsigned`; OIDFVP-HAIP-API-03 writes it as "openid4vp-1-unsigned".
