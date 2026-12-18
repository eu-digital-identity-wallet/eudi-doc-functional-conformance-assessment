# WS_RP_MS_ProtocolMessages_187

## Objective

Verify that when a claims path pointer applied to a mdoc credential does not contain exactly two components, the Wallet does not present a credential, and responds with an error (detailed or not) or discontinues the transaction.

## References

- [CIR 2024/2982 amended] Article 3(3), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-04
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [OpenID4VP] section 7.2, 7.2.1, 6.3, 8.5
- [RFC6749] sections 4.1.1, 4.1.2.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in mdoc format

## Preconditions

1. Wallet is set to `default_configuration_1`
2. Wallet holds 'default_credential_A' in mdoc format.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request containing a DCQL query with one Credential Query matching 'default_credential_A' in mdoc format and one Claims Query whose `path` is a non-empty array of strings that does not contain exactly two components.

## Expected results

1. The Wallet does not complete the presentation interaction, and
    1. aborts the interaction with the Verifier, either by
        1. responding with an error `invalid_request`, or
        2. responding by returning an error without any details, or
        3. discontinuing the interaction, e.g. by closing the communication channel, if applicable.
    2. if any response is shared to the Verifier, the response does not include a `vp_token`.
