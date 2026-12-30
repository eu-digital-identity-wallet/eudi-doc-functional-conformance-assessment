# WS_RP_MS_ProtocolMessages_243

## Objective

Verify that the Wallet returns an error when in a JWS JSON Serialization signed request over the DC API, the `trust_chain` JWS header is present within the payload. it MUST only be present in the protected header of the signed object in the signatures array.

## References

- [CIR 2024/2982 amended] Article 3(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-API-01
- [ETSI TS 119 472-2] section 6.5.1 OIDFVP-HAIP-API-01
- [HAIP] section 5, 5.2
- [OpenID4VP] sections 5.9.3, 8.5
- [OpenID4VP] Appendix A.2, A.3.2.2
- [RFC7515] section 7.2.1
- [RFC6749] sections 4.1.1, 4.1.2.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation via the W3C Digital Credentials API or equivalent platform API.
Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A'.
3. Wallet and Verifier are engaged via the DC API, and a presentation using OpenID4VP has been initiated.
4. The tester operates an OpenID Federation Trust Anchor whose Entity Identifier is an HTTPS URL under the tester's control and whose Entity Configuration is valid and can be retrieved. The Verifier is an Entity of that federation, and its Client Identifier is `openid_federation:` followed by its Entity Identifier.

## Test Scenario

1. The Verifier submits a JWS JSON Serialization signed OpenID4VP Request over the DC API whose signature object carries that Client Identifier in its protected header and in which `trust_chain` is placed in the payload and in no protected header of a signature object.

## Expected results

1. The Wallet returns an error (e.g. `invalid_request`) or discontinues the interaction.

## Comments

- No text of the EUDI profile requires a Wallet to support the `openid_federation` Client Identifier Prefix; for signed requests [HAIP] section 5 requires `x509_hash`. A Wallet that supports the prefix does not accept the request because `trust_chain` is not in the protected header of the signature object, and a Wallet that does not support the prefix does not accept it because of the prefix; in both cases no Credential is presented.
