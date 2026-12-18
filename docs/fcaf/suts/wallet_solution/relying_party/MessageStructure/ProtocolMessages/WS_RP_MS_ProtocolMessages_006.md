# WS_RP_MS_ProtocolMessages_006

## Objective

Verify that the Wallet rejects a Request Object where the typ header parameter is missing.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [OpenID4VP] section 5
- [RFC9101]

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

## Test Scenario

1. Verifier sends an Authorization Request via redirects using a Signed Request Object by reference (`request_uri` parameter), where the Request Object:
    1. contains all minimal required parameters to request 'default_credential_A',
    2. is valid, including a valid signature,
    3. has no `typ` header parameter.

## Expected results

1. Wallet aborts the presentation interaction, and informs the user on the invalid request, if applicable.
