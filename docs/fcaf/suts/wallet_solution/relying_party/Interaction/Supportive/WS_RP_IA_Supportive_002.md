# WS_RP_IA_Supportive_002

## Objective

Verify that upon any HTTP error response from the Request-URI endpoint the Wallet terminates the process.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [HAIP] section 5.1
- [OpenID4VP] section 5.10.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds a Credential.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends an Authorization Request containing a `request_uri` (retrieved by the Wallet using either HTTP GET or POST).
2. The Verifier's Request URI endpoint responds to the Wallet's retrieval attempt with the HTTP status code `500`.

## Expected results

1. The Verifier's Request URI endpoint receives an HTTP request (GET or POST) from the Wallet.
2. After receiving the HTTP error response, the Wallet terminates the process and does not initiate the presentation flow; it sends no further requests, no `vp_token` is returned and no response is sent to the Verifier.

## Comments

That a Wallet that terminates request processing returns no response to the Verifier, also no error response, is stated in OpenID4VP 1.1 (Editor's draft), section 5.10.1.
