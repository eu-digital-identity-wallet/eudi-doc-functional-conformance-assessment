# WS_RP_SM_DeviceBinding_006

## Objective

Verify that when the Wallet receives a Verifier Info attestation of a type NOT defined or supported by the active profile, the Wallet ignores the unrecognized attestation type and continues processing the rest of the request.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-01
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-01
- [OpenID4VP] section 5.1, 5.11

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

1. The Verifier sends an otherwise valid Authorization Request requesting 'default_credential_A', whose `verifier_info` array contains, next to the entry with a valid registration certificate (`format` `registration_cert`), a second entry whose `format` is `"urn:example:unknown_attestation"`, an attestation type the Wallet does not recognize.

## Expected results

1. The Wallet ignores the unrecognized `verifier_info` entry and responds with a presentation of 'default_credential_A'.

## Comments

- This case tests a recommendation: [OpenID4VP] section 5.11 states that Wallets SHOULD ignore any unrecognized or unsupported Verifier Info types. A Wallet that does not present because of the unrecognized entry deviates from that recommendation.
- The registration certificate is carried in the `data` member in JWT format and is valid as read in the errata "ETSI TS 119 472-2 v1.2.1 (2026-03) and ETSI TS 119 472-3 v1.1.1 (2026-03) - Format and encoding of the registration certificate in the `verifier_info`, `euWrprc` and `issuer_info` elements" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694) and "ETSI TS 119 475 v1.2.1 (2026-03) - Validation of the wallet-relying party registration certificate (WRPRC)" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705).
