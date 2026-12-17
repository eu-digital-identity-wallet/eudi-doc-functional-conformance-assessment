# WS_RP_MS_Metadata_109

## Objective

Verify that when the Wallet receives an Authorization Request where some Verifier metadata is provided outside the `client_metadata` parameter, the Wallet ignores such metadata and processes only what is contained within `client_metadata`.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-18
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-19
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-18
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-19
- [OpenID4VP] sections 5, 5.1, 5.9.3

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request with `response_mode` `direct_post.jwt`. The response-encryption public key is provided in the `jwks` member of `client_metadata`; a different (decoy) encryption key is placed outside `client_metadata`, in a `jwks` parameter at the top level of the Request Object. The DCQL query requests 'default_credential_A'.

## Expected results

1. The Wallet returns an Authorization Response encrypted to the `client_metadata` key, not to the decoy placed outside it, and presents 'default_credential_A'.
