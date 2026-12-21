# WS_RP_MS_ProtocolMessages_037

## Objective

Test that when wallet receives a `response_type` of `vp_token` in an Authorization Request, the Wallet does NOT contain an OAuth 2.0 Authorization Code, Access Token, or Access Token Type in a successful response to the grant request.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] section 5.6

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds at least one credential matching the `dcql_query` in the Authorization Request.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request with `response_type` = `vp_token` and `response_mode` = `direct_post.jwt` that requests 'default_credential_A'.

## Expected results

1. Wallet returns an encrypted Authorization Response to the Verifier's `response_uri`; the decrypted `response` contains the `vp_token` and does NOT contain an OAuth 2.0 Authorization Code (`code`), Access Token (`access_token`), or Access Token Type (`token_type`) parameter.
