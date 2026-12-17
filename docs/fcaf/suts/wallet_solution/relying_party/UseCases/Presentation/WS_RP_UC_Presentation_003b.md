# WS_RP_UC_Presentation_003b

## Objective

Verify that a Wallet rejects an OAuth 2.0 scope-based Presentation request. Under HAIP, Presentation requests MUST use the `dcql_query` parameter and the `scope`-based mechanism of [OpenID4VP] section 5.5 is not permitted, so the Wallet must not present a credential in response to a scope-only Authorization Request.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] sections 5.1, 5.2, 5.5, 8.5
- [RFC6749] section 4.1.2.1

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

1. The Verifier sends an Authorization Request that carries only a `scope` parameter set to a scope value for 'default_credential_A' (where the Wallet supports `scope` values, a value that the Wallet maps to a DCQL query for 'default_credential_A' according to the information provided with its ICS), and no `dcql_query` parameter.

## Expected results

1. The Wallet does not complete the presentation interaction, and
    1. aborts the interaction with the Verifier, either by
        1. responding with an error `invalid_request`, or
        2. responding by returning an error without any details, or
        3. discontinuing the interaction, e.g. by closing the communication channel, if applicable.
    2. if any response is shared to the Verifier, the response does not include a `vp_token`.

## Comments

HAIP requires `dcql_query` for Presentation requests; the scope-based mechanism in [OpenID4VP] section 5.5 is not an option under HAIP. This test therefore asserts refusal of a scope-only request.
