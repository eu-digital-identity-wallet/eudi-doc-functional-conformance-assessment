# WS_RP_SM_TransportSecurity_005

## Objective

Verify that the Wallet does not establish a connection to a Verifier endpoint presenting a TLS server certificate that fails identity verification.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.6
- [HAIP] section 5.1
- [OpenID4VP] section 14.6
- [RFC9101] section 8
- [RFC6125]

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
3. Verifier offers a `request_uri` endpoint that is valid and trusted in all respects other than as specified in the Test Scenario.

## Test Scenario

1. Verify what is received by the Verifier, for an Authorization Request whose `request_uri` points to an endpoint presenting a TLS server certificate whose identity does not match the expected server identity per [RFC6125].

## Expected results

1. The Wallet's attempt to connect to the `request_uri` endpoint has the following characteristics:
    1. No TLS connection is established, or the Wallet closes the connection without sending an HTTP request.
    2. The Verifier receives no Authorization Response containing a `vp_token`.
