# WS_RP_MS_CredentialFormats_037

## Objective

Verify that Wallet supports ISO mdoc and IETF SD-JWT VC in the presentation flow when `default_credential_A` matching `format` `mso_mdoc` and `default_credential_B` matching `format` `dc+sd-jwt`.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-04
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-05
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [HAIP] sections 5, 5.3.1, 5.3.2, 6
- [OpenID4VP] sections 6.1, 6.4.2, 8.1, B.2.3, B.3.5

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Credential in mdoc format
Credential in SD-JWT VC format

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A' in format `mso_mdoc` and 'default_credential_B' in format `dc+sd-jwt`.
3. End-user interacts with the Verifier, triggering the Verifier to send a presentation request.

## Test Scenario

1. The Verifier sends an Authorization Request whose `dcql_query`.credentials contains `id`,`format` equals `mso_mdoc` and `meta` with `doctype_value` matching 'default_credential_A' and `id`,`format` equals `dc+sd-jwt` and `meta` with `vct_values` matching 'default_credential_B', with no `credential_sets`.

## Expected results

1. The Verifier receives and decrypts the Authorization Response. Its `vp_token` contains two entries keyed by the respective DCQL query IDs, each containing an array with one presentation:
    1.1 'default_credential_A' in `mso_mdoc` format.
    1.2 'default_credential_B' in `dc+sd-jwt` format.

## Comments

Because when `credential_sets` is absent all Credentials listed in `credentials` are required.
