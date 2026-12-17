# WS_RP_MS_Metadata_105

## Objective

Verify that the Wallet ignores an unrecognized metadata parameter in the `client_metadata` parameter of an Authorization Request and processes the request with the defined ones.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-18
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-18
- [OpenID4VP] section 5.1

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

1. The Verifier sends an Authorization Request whose `client_metadata` contains the defined metadata parameters plus one unknown parameter `x_unknown`. The DCQL query requests 'default_credential_A'.

## Expected results

1. The Wallet ignores `x_unknown`, accepts the request, and responds with a presentation of 'default_credential_A'.
