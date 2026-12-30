# WS_RP_SM_SessionBinding_043

## Objective

Verify that the Wallet includes the nonce of the Authorization Request in the Presentation, binding it to the authentication transaction, for a Credential in SD-JWT VC format supporting Cryptographic Holder Binding.

## References

- [CIR 2024/2982 amended] Article 5(3)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-05
- [ETSI TS 119 472-2] section 6.6
- [OpenID4VP] sections 5.2, 14.1.2, B.3.6

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in SD-JWT VC format
Credential with Key Binding
Presentation using OpenID4VP

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
3. Verifier sent a valid, trusted Authorization Request containing a nonce, as specified in the Test Scenario, requesting 'default_credential_A', which is key bound, in SD-JWT VC format.
4. End-User authorized the presentation.
5. Wallet sent an Authorization Response, received and successfully decrypted by the Verifier, containing a `vp_token` parameter with syntactically correct presentation(s).

## Test Scenario

1. Verify the `nonce` claim of the Key Binding JWT of the Presentation in the `vp_token`, for an Authorization Request whose nonce is a fresh value not used in any previous request in this test session.

## Expected results

1. The value of the `nonce` claim of the Key Binding JWT in the Presentation of 'default_credential_A' is the value of the `nonce` parameter of the Authorization Request.
