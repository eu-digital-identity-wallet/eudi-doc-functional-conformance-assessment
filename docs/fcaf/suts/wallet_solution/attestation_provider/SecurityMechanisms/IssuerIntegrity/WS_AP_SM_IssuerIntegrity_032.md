# WS_AP_SM_IssuerIntegrity_032

## Objective

When a SD-JWT VC credential is issued, if its `_sd_alg` claim has a value that the wallet does not understand, verify the credential is rejected by the wallet.

## References

- [CIR 2024/2982 amended] Article 4(3)(d)
- [CIR 2024/2979 amended] Article 8
- [CIR 2024/2979 amended] Annex II EAA-5.1-01
- [ETSI TS 119 472-1] clause 5.1 EAA-5.1-01
- [RFC9901] sections 4.1.1, 7.1 and 7.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in SD-JWT VC format

## Preconditions

1. Wallet is set to `default_configuration_1`.

## Test Scenario

1. Issuer A issues the SD-JWT VC variant of `default_credential_A` to the wallet with selectively disclosable claims, digests calculated with SHA-256 and an `_sd_alg` claim whose value is a string that no specification defines as a hash algorithm identifier (for example `fcaf_unknown_hash`).

## Expected results

1. The Wallet does not store the Credential and does not make it available for use. The End-user is informed that the Credential was not accepted, if applicable.
