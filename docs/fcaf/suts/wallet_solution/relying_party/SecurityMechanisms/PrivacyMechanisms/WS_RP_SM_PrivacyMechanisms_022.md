# WS_RP_SM_PrivacyMechanisms_022

## Objective

Verify that the HTTP POST the Wallet sends to the Verifier's `response_uri` contains no personally identifiable information except what the flow requires and the End-User authorized.

## References

- [CIR 2024/2982 amended] Article 3(9)(b), 5(2)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] section 15.8

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects
Same-device flow

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
3. The Authorization Request is a signed Request Object served at a `request_uri`, with `response_mode` `direct_post.jwt`.

## Test Scenario

1. The Verifier sends a valid Authorization Request for 'default_credential_A', naming the claims to be shared. The End-User consents, and the Wallet sends the HTTP POST to the `response_uri`.
2. The Verifier captures that POST and decrypts the Authorization Response.
3. Check the decrypted body contains only the Presentation of the claims named in the Authorization Request.

## Expected results

1. The Verifier receives the Authorization Response POST and decrypts it.
2. The request URL, headers, and cookies contain no identifier of the End-User, their device, or a Credential, other than the IP address and the TLS connection that HTTP itself sends.
3. It contains no other claim value and no other identifier of the End-User, their device, or a Credential.

## Comments

Tool test. Consent is set-up only. A header that only identifies the Wallet software is out of scope.
