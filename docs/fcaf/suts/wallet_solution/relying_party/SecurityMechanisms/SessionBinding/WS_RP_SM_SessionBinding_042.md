# WS_RP_SM_SessionBinding_042

## Objective

Verify that the Wallet links every Presentation returned in the VP Token to the Client Identifier and the nonce of the Authorization Request, for a request matching more than one Credential in SD-JWT VC format.

## References

- [CIR 2024/2982 amended] Article 5(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-05
- [ETSI TS 119 472-2] section 6.6
- [OpenID4VP] sections 14.1.2, B.3.6

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in SD-JWT VC format
Credential with Key Binding
Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A' and 'default_credential_B', which are key bound.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. Verifier sent a valid, trusted Authorization Request containing a Client Identifier and a nonce, and a DCQL query as specified in the Test Scenario.
5. End-User authorized the presentation.
6. Wallet sent an Authorization Response, received and successfully decrypted by the Verifier, containing a `vp_token` parameter with syntactically correct presentations.

## Test Scenario

1. Verify the Key Binding JWT of each Presentation in the `vp_token`, for a DCQL query whose `credentials` array contains two Credential Queries with distinct `id` values, one matching 'default_credential_A' and one matching 'default_credential_B', both in SD-JWT VC format, and which contains no `credential_sets` property.

## Expected results

1. The Key Binding JWT of each Presentation in the `vp_token` has the following characteristics:
    1. Its `aud` claim is the Client Identifier of the Authorization Request, including the Client Identifier Prefix.
    2. Its `nonce` claim is the value of the `nonce` parameter of the Authorization Request.
