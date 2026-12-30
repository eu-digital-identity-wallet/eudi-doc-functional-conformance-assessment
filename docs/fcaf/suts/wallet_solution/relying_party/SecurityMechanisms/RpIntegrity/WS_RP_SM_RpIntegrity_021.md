# WS_RP_SM_RpIntegrity_021

## Objective

Verify that when the Wallet receives a Request Object using the `x509_hash` Client Identifier Prefix where non-key Verifier metadata is provided outside the `client_metadata` parameter, the Wallet ignores such metadata and processes only what is contained within `client_metadata`.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-18
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-18
- [OpenID4VP] sections 5.1, 5.9.3, 11.1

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

1. The Verifier sends a Request Object using the `x509_hash` prefix. The `vp_formats_supported` member of `client_metadata` lists `mso_mdoc`; a different (decoy) `vp_formats_supported` that lists only `dc+sd-jwt` is placed outside `client_metadata`, as a parameter at the top level of the Request Object. The DCQL query requests 'default_credential_A' in the `mso_mdoc` format.

## Expected results

1. The Wallet accepts the request and presents 'default_credential_A' in the `mso_mdoc` format.

## Comments

The Wallet uses the `vp_formats_supported` value from inside `client_metadata`, ignores the decoy value outside it, and accepts the request and presents 'default_credential_A'.
