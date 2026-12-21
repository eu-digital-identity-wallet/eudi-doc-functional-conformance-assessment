# WS_RP_SM_RpIntegrity_051

## Objective

Verify that the Wallet rejects a signed Request Object whose x5c header does not hold the Wallet-Relying Party Access Certificate (WRPAC) as its first element.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-23
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-02
- [ETSI TS 119 472-2] section 6.4.2 OIDFVP-HAIP-REDIRECTS_RO-02
- [OpenID4VP] section 5.9.3
- [HAIP] section 5.1
- [RFC9101] section 6.2

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_specific | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet trusts the trust anchor of the Relying Party's WRPAC (i.e. through the EUDI trust lists).
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.

## Test Scenario

1. Verifier sends a signed Request Object that requests 'default_credential_A' and whose JWS protected header carries an `x5c` parameter whose first element is an intermediate CA certificate rather than the WRPAC that produced the signature, with the remaining certificate path otherwise present up to but excluding the trust anchor. The Client Identifier is `x509_hash:` followed by the hash of that first element.

## Expected results

1. Wallet aborts the presentation interaction without sending a response to the Verifier (also no error response), and informs the user the Relying Party could not be authenticated, if applicable.

## Comments

- The signature of the Request Object does not validate with the public key of the certificate in the first `x5c` element, so the Wallet cannot validate it. That the Wallet then ends the processing and returns no response to the Relying Party, also no error response, follows the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) - Response of a Wallet Unit to a Request Object whose signature it cannot validate, clause 6.4" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/706).
