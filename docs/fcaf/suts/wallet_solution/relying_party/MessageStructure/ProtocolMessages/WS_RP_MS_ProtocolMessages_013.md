# WS_RP_MS_ProtocolMessages_013

## Objective

Verify that the Wallet successfully evaluates a valid `dcql_query` whose `credential_sets` offers two alternative options, each matched by a credential the Wallet holds, and presents the credential of one of the options.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] sections 6.2, 6.4.2, 6.4.3

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A' and 'default_credential_B'.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request with a `dcql_query`:
    1. `credentials` contains two Credential Queries: `id` `cred_a` (`format` `dc+sd-jwt`, `meta` requesting the verifiable credential type of 'default_credential_A') and `id` `cred_b` (`format` `dc+sd-jwt`, `meta` requesting the verifiable credential type of 'default_credential_B').
    2. `credential_sets` contains one Credential Set Query with `options` `[["cred_a"], ["cred_b"]]`
2. The user approves the presentation and, where the Wallet offers a choice, selects one of the two credentials to present.

## Expected results

1. The Wallet asks the user to approve a presentation that satisfies the request.
2. The Wallet responds with an Authorization Response containing a `vp_token` that presents exactly one credential, either 'default_credential_A' under `cred_a` or 'default_credential_B' under `cred_b`, and does not include the other credential.
