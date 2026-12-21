# WS_RP_MS_ProtocolMessages_201

## Objective

Test the wallet always uses the full Client Identifier, including the prefix if provided.

## References

- [CIR 2024/2982 amended] Article 5(2), 5(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] sections 5, 14.9, B.3.6
- [RFC6749]

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in SD-JWT VC format
Credential with Key Binding
Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends a signed Authorization Request whose `client_id` uses the `x509_hash` Client Identifier Prefix (`x509_hash:` followed by the hash of the Verifier's access certificate) and a `dcql_query` with one Credential Query: `id` `cred_a`, `format` `dc+sd-jwt`, matching 'default_credential_A'.

## Expected results

1. The Authorization Response contains a `vp_token` that presents 'default_credential_A' under `cred_a`; the `aud` claim of its Key Binding JWT is the full Client Identifier of the request, including the prefix `x509_hash:`.
