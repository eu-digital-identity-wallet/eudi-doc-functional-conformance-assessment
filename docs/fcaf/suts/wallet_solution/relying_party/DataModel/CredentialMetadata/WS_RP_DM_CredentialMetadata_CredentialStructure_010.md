# WS_RP_DM_CredentialMetadata_CredentialStructure_010

## Objective

Test that if the credentials' property `claim_sets` is present then it is used as per the rules defined in [OpenID4VP] 6.4.1

## References

- [CIR 2024/2982 amended] Article 5(2), 5(4)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] section 5
- [OpenID4VP] section 6.4.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A', which can satisfy both options in the `claim_sets`.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request whose DCQL query requests 'default_credential_A' with a `claims` array and a `claim_sets` offering two options:
    1. Option 1: the selectively disclosable claim `attribute_A` of 'default_credential_A'.
    2. Option 2: the selectively disclosable claim `attribute_B` of 'default_credential_A'.

## Expected results

1. The Wallet responds with a presentation of 'default_credential_A' that discloses exactly the claim of the first option (the first satisfiable `claim_sets` option, per [OpenID4VP] section 6.4.1) and no other selectively disclosable claim.

## Comments

This case tests a recommendation: [OpenID4VP] section 6.4.1 states that the Wallet SHOULD return the first option that it can satisfy. A Wallet that returns the second option deviates from that recommendation.
