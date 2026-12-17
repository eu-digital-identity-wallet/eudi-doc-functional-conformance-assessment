# WS_RP_SM_TrustMechanisms_027

## Objective

Verify that when the wallet-relying party registration certificate (WRPRC) received in the request is not issued by a valid trusted provider of wallet-relying party registration certificates, the Wallet warns the wallet user that the wallet-relying party could not be validated, does not present the request as successfully validated, and requires the user's explicit approval to proceed.

## References

- [CIR 2024/2982 amended] Article 3(4)
- [CIR 2024/2982 amended] Annex II WRP-VALIDATION-02
- [CIR 2024/2982 amended] Annex II WRP-VALIDATION-03
- [ETSI TS 119 475] section 5.1.3, 5.2.4
- [OpenID4VP] section 5.11

## Profile applicability

Wallet allows the user to approve a request whose registration certificate failed validation.

## EUDI-wallet relevancy

EUDI_specific | EUDI_required

## Technology

Presentation using OpenID4VP
WRPRC

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet trusts the CA issuing the Relying Party's WRPAC (i.e. through the EUDI trust lists).
3. The provider that issued the WRPRC is NOT a trusted provider of wallet-relying party registration certificates (i.e. it does not chain to a trust anchor in the EUDI trust lists).
4. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. Verifier sends a Request Object to the Wallet that requests 'default_credential_A', has a valid WRPAC and a valid signature from the WRPAC, and contains a `verifier_info` property with `format` `registration_cert` whose `data` is a WRPRC in JWT format issued by an untrusted provider.
2. User gives explicit approval overriding the warning.

## Expected results

1. The Wallet warns the user that the wallet-relying party could not be validated, does not present the request as successfully validated, and requires the user's explicit approval to proceed (silence or pre-ticked boxes do not suffice).
2. The Wallet responds with a presentation of 'default_credential_A'.

## Comments

- The `data` value is the registration certificate in JWT format, without a further base64url encoding, as read in the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) and ETSI TS 119 472-3 v1.1.1 (2026-03) - Format and encoding of the registration certificate in the `verifier_info`, `euWrprc` and `issuer_info` elements" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694).
- That the signing certificate of a registration certificate is validated with a trust anchor of the list of providers of wallet-relying party registration certificates is one of the checks read in the erratum "ETSI TS 119 475 v1.2.1 (2026-03) - Validation of the wallet-relying party registration certificate (WRPRC)" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705).
