# WS_RP_MS_ProtocolMessages_234

## Objective

Verify that when a non-negative integer component of a claims path pointer names an index that does not exist in some of the currently selected arrays of a credential in SD-JWT VC format, the Wallet removes those arrays from the selection and presents the remaining referenced claims.

## References

- [CIR 2024/2982 amended] Article 5(2), 5(4)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-05
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [OpenID4VP] section 7.1.1, 6.4, 6.4.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in SD-JWT VC format

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A' in SD-JWT VC format.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. Verifier sent a valid, trusted Authorization Request containing a DCQL query with one Credential Query matching 'default_credential_A', requesting presentation in SD-JWT VC format.
5. End-User authorized the presentation.
6. Wallet sent an Authorization Response, received and successfully decrypted by the Verifier, containing a syntactically correct `vp_token` parameter with syntactically correct presentation(s).

## Test Scenario

1. Verify the claims disclosed in the presentation in the `vp_token`, for a Claims Query whose `path` consists of the name of a claim of 'default_credential_A' whose value is an array of two or more arrays of differing length, followed by a null, followed by an index that exists in at least one but not all of those inner arrays.

## Expected results

1. The presentation of 'default_credential_A' in the `vp_token` discloses exactly one claim value from each inner array that has an element at the requested index, and no other unrequested selectively disclosable data element is disclosed.
