# WS_RP_IA_Metadata_012

## Objective

Verify that when the Wallet receives a Request Object using Static Discovery metadata with the aud claim set to the SIOPv2 static identifier "https://self-issued.me/v2", it accepts and processes the request.

## References

- [CIR 2024/2982 amended] Article 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-22
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-22
- [OpenID4VP] section 5.8, 13.1.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. Verifier sends an Authorization Request without the `request_uri_method` parameter, so that Static Discovery metadata is used, and a Request Object with the `aud` claim set to "https://self-issued.me/v2" and a `dcql_query` requesting 'default_credential_A'.

## Expected results

1. The Wallet accepts the Request Object and returns an Authorization Response with a `vp_token` that presents 'default_credential_A'.
