# WS_RP_SM_TrustMechanisms_032

## Objective

Verify that the Wallet warns the user before any disclosure when the wallet-relying party requests an attribute that is not registered in its wallet-relying party registration certificate (WRPRC), even though the attestation itself is registered.

## References

- [CIR 2024/2982 amended] Article 3(4)
- [CIR 2024/2982 amended] Annex II WRP-OVERASKING-01
- [CIR 2024/2982 amended] Annex II WRP-OVERASKING-02
- [CIR 2024/2982 amended] Annex II WRP-OVERASKING-03
- [ETSI TS 119 475] section 5.1.3, 5.2.4
- [OpenID4VP] section 5.11

## Profile applicability

Wallet allows the user to continue after an overasking warning.

## EUDI-wallet relevancy

EUDI_specific | EUDI_required

## Technology

Presentation using OpenID4VP
WRPRC

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet trusts the CA issuing the Relying Party's WRPAC (i.e. through the EUDI trust lists).
3. Wallet trusts the provider issuing the Relying Party's WRPRC (i.e. through the EUDI trust lists).
4. The Relying Party's WRPRC registers the attestation of 'default_credential_A' with `attribute_A` and not with `attribute_B`.
5. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. Verifier sends a Request Object to the Wallet that has a valid WRPAC and a valid WRPRC, and requests 'default_credential_A' with `attribute_A` and `attribute_B`, of which `attribute_B` is not registered in the WRPRC.
2. User gives explicit approval overriding the warning.

## Expected results

1. Before any disclosure, the Wallet warns the user that the wallet-relying party is requesting more information than it has registered, and requires the user's explicit approval to proceed (silence or pre-ticked boxes do not suffice).
2. The Wallet responds with a presentation of 'default_credential_A' with the requested attributes.

## Comments

The registration certificate is carried in the `data` member in JWT format and is valid as read in the errata "ETSI TS 119 472-2 v1.2.1 (2026-03) and ETSI TS 119 472-3 v1.1.1 (2026-03) - Format and encoding of the registration certificate in the `verifier_info`, `euWrprc` and `issuer_info` elements" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694) and "ETSI TS 119 475 v1.2.1 (2026-03) - Validation of the wallet-relying party registration certificate (WRPRC)" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705).
