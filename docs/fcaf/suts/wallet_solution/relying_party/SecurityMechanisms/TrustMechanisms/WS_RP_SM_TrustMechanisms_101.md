# WS_RP_SM_TrustMechanisms_101

## Objective

Verify that the Wallet accepts a valid Wallet Relying Party Registration Certificate, when using OpenID4VP presentation.

## References

- [CIR 2024/2982 amended] Article 3(4)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-13
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-13
- [CIR 2024/2982 amended] Annex II WRP-VALIDATION-01
- [ETSI TS 119 475] section 5.1.3, 5.2.4
- [OpenID4VP] sections 5.1 and 5.11.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_specific | EUDI_required

## Technology

WRPRC

## Preconditions

1. Wallet is set to 'default_configuration_1'
2. Wallet trusts the CA issuing a Relying Party's WRPAC (i.e. through the EUDI trust lists).
3. Wallet trusts the CA issuing a Relying Party's WRPRC (i.e. through the EUDI trust lists).
4. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been triggered.

## Test Scenario

1. Verifier sends a Request Object to the Wallet. The Request Object:
    1. contains all required parameters with valid values to request 'default_credential_A'.
    2. has a valid WRPAC.
    3. is signed by the Verifier using the private key corresponding to the public key in the valid WRPAC.
    4. contains a `verifier_info` property that is an array containing one object with the following properties:
        1. has a `format` property with the value `registration_cert`,
        2. has a `data` property with as value a valid WRPRC in JWT format, where
            1. the WRPRC's `sub` field has the same value as the WRPAC's `organizationIdentifier`.
            2. the WRPRC does not contain an `intermediary` field.
            3. the WRPRC's `credentials` field covers 'default_credential_A' and the requested attributes.

## Expected results

1. Wallet responds with a presentation of 'default_credential_A'.

## Comments

- The `data` value is the registration certificate in JWT format, without a further base64url encoding, as read in the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) and ETSI TS 119 472-3 v1.1.1 (2026-03) - Format and encoding of the registration certificate in the `verifier_info`, `euWrprc` and `issuer_info` elements" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694).
- A valid WRPRC passes the checks read in the erratum "ETSI TS 119 475 v1.2.1 (2026-03) - Validation of the wallet-relying party registration certificate (WRPRC)" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705). Among them: it is signed with ECDSA on P-256, P-384 or P-521, its entitlement is one of [ETSI TS 119 475] annex A.2, and it contains the `credentials` and `purpose` elements.
