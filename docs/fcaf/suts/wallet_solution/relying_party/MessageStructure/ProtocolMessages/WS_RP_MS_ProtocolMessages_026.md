# WS_RP_MS_ProtocolMessages_026

## Objective

Verify that the Wallet returns an `invalid_transaction_data` error when the `credential_ids` field inside a `transaction_data` object is not a non-empty array of strings.

## References

- [CIR 2024/2982 amended] Article 3(3), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [OpenID4VP] sections 5.1, 8.4, 8.5

## Profile applicability

Wallet supports the `transaction_data` request parameter.

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
3. Wallet holds a credential that satisfies the Verifier's request.

## Test Scenario

1. Verifier sends an Authorization Request containing a `transaction_data` array with one transaction data object of a type that the Wallet supports according to the information provided with its ICS, where `credential_ids` is set to a non-array value, the string `cred_a` (the `id` of the Credential Query in the `dcql_query`).

## Expected results

1. The Wallet does not present and returns error `invalid_transaction_data`; no `vp_token` is returned.
