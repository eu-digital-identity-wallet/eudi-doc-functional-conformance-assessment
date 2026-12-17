# WS_RP_DM_CredentialMetadata_CredentialStructure_007

## Objective

Test when valid `credential_sets` is present, the Wallet can handle these and applies the constraints when processing the request.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] sections 6.2, 6.4.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`
2. Wallet holds 'default_credential_A' and 'default_credential_B'.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request whose DCQL query lists both 'default_credential_A' (`id` `cred_a`) and 'default_credential_B' (`id` `cred_b`) in `credentials`, with a `credential_sets` of `options` `[["cred_a"]]`.

## Expected results

1. The Wallet responds with a presentation of 'default_credential_A' only, and does not include 'default_credential_B' as it is not referenced by the `credential_sets` option.
