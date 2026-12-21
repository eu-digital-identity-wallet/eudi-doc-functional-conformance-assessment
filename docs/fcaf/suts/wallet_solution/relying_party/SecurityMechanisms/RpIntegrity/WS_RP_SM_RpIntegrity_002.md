# WS_RP_SM_RpIntegrity_002

## Objective

Verify that when the Wallet receives a signed Request Object via the DC API with an invalid signature, it responds with an error (detailed or not) or discontinues the transaction.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-23
- [HAIP] section 5.2
- [OpenID4VP] sections 5.9.3, 8.5, Appendix A.3.2, A.4
- [RFC9101] section 6.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged via the DC API, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. The Verifier sends a signed Request Object via the DC API that uses `x509_hash`, requests 'default_credential_A' and is valid, except that its signature value is invalid (e.g. using a XOR pattern on a valid signature value).

## Expected results

1. The Wallet does not complete the presentation interaction, and
    1. aborts the interaction with the Verifier, either by
        1. responding with an error `invalid_request_object`, or
        2. responding by returning an error without any details, or
        3. discontinuing the interaction, e.g. by closing the communication channel, if applicable.
    2. if any response is shared to the Verifier, the response does not include a `vp_token`.
