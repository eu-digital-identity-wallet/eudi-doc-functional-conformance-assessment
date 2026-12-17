# WS_RP_MS_Metadata_134

## Objective

Verify that when the Wallet requires encrypted Request Objects, it advertises its public encryption keys in `wallet_metadata`.jwks, and successfully decrypts the encrypted Request Object returned by the Verifier.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] section 5.10

## Profile applicability

Wallet supports the Request URI Method `post`.
Wallet requires the Verifier to encrypt the Request Object.

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request containing a `request_uri` and a `request_uri_method` parameter with the value `post` to the wallet.
2. The Verifier returns, from the Request URI endpoint, a Request Object requesting 'default_credential_A', encrypted to one of the public keys supplied by the Wallet.
3. The User approves the request.

## Expected results

1. The Wallet sends an HTTP POST request to the `request_uri` containing a `wallet_metadata` parameter whose `jwks` member contains one or more public encryption keys.
2. The Wallet presents the request for 'default_credential_A' to the User for approval.
3. The Wallet sends an Authorization Response containing a `vp_token` with a presentation of 'default_credential_A'.

## Comments

This case tests a recommendation: [OpenID4VP] section 5.10 states that a Wallet that requires the Verifier to encrypt the Request Object SHOULD use the `jwks` parameter within the `wallet_metadata` parameter to pass public encryption keys. A Wallet that passes its keys in another way deviates from that recommendation.
