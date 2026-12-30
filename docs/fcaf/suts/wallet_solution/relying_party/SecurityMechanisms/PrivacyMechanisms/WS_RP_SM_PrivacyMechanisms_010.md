# WS_RP_SM_PrivacyMechanisms_010

## Objective

Verify that the HTTP request the Wallet sends to the Verifier's `request_uri` contains no identifier of the End-User, their device, or a Credential.

## References

- [CIR 2024/2982 amended] Article 5(1)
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

1. The Verifier sends a valid Authorization Request containing a `request_uri` and the selected retrieval method, without the Request Object.
2. The Wallet retrieves the Request Object. Capture and inspect the Wallet's retrieval request, including the headers, cookies, and body.

## Expected results

1. The Verifier receives the retrieval request at the `request_uri`.
2. That request's URL, headers, cookies, and body contain no personally identifiable information. For this case, that is any identifier of the End-User, their device, or a Credential, other than the IP address and the TLS connection that HTTP itself sends.

## Comments

Tool test. Judge the HTTP trace of the `request_uri` fetch.

A header that only identifies the Wallet software is not a fail here.
