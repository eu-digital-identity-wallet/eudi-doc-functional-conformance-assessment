# WS_RP_MS_Metadata_135

## Objective

Verify that when the Wallet has indicated that encryption is required (via `wallet_metadata`.jwks and supported algorithms) and the Verifier returns an unencrypted Request Object, the Wallet rejects the Request Object.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] sections 5.10, 5.10.1, 8.5

## Profile applicability

Wallet supports the Request URI Method `post`.
Wallet requires the Verifier to encrypt the Request Object.

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request containing a `request_uri` parameter and a `request_uri_method` parameter with the value `post`.
2. The Verifier returns, from the Request URI endpoint, an unencrypted Request Object requesting 'default_credential_A'.

## Expected results

1. The Wallet sends an HTTP POST request to the `request_uri` containing a `wallet_metadata` parameter whose `jwks` member contains one or more public encryption keys.
2. The Wallet does not proceed with the presentation flow and returns an error or discontinues the interaction; no `vp_token` is returned.
