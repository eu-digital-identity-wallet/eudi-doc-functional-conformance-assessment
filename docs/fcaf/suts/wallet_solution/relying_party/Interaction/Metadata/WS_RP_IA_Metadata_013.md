# WS_RP_IA_Metadata_013

## Objective

Verify that when the Wallet receives a Request Object using Static Discovery metadata with an aud claim whose value is NOT the SIOPv2 static identifier "https://self-issued.me/v2", it responds with an error (detailed or not) or discontinues the transaction.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-22
- [ETSI TS 119 472-2] section 6.3.2.2 OIDFVP-HAIP-COMMON-REQ-RO-22
- [OpenID4VP] section 5.8, 5.10.1, 8.5, 13.1.1
- [RFC9101] section 4
- [RFC7519] section 4.1.3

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

1. Verifier sends an Authorization Request without the `request_uri_method` parameter, so that Static Discovery metadata is used, and a Request Object with the `aud` claim set to `https://not-this-wallet.example.org`, a value that is neither "https://self-issued.me/v2" nor an identifier of the Wallet.

## Expected results

1. The Wallet does not complete the presentation interaction, and
    1. aborts the interaction with the Verifier, either by
        1. responding with an error `invalid_request_object` or `invalid_request`, or
        2. responding by returning an error without any details, or
        3. discontinuing the interaction, e.g. by closing the communication channel, if applicable.
    2. if any response is shared to the Verifier, the response does not include a `vp_token`.
