# WS_RP_MS_ProtocolMessages_184

## Objective

Verify that the first component of a claims path pointer applied to an ISO mdoc Credential identifies the namespace, by requesting a data element identifier that is present in two namespaces of the Credential and confirming that the Wallet discloses the one in the named namespace.

## References

- [CIR 2024/2982 amended] Article 5(2), 5(4)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-01
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-04
- [ETSI TS 119 472-2] section 6.3.1 OIDFVP-HAIP-GEN-01
- [OpenID4VP] section 7.2, 7.2.1, 6.4, 6.4.1

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Credential in mdoc format

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet holds 'default_credential_A' in mdoc format.
3. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
4. Verifier sent a valid, trusted Authorization Request containing a DCQL query with one Credential Query matching 'default_credential_A', requesting presentation in mdoc format.
5. End-User authorized the presentation.
6. Wallet sent an Authorization Response, received and successfully decrypted by the Verifier, containing a syntactically correct `vp_token` parameter with syntactically correct presentation(s).

## Test Scenario

1. Verify the data elements disclosed in the presentation in the `vp_token`, for a Claims Query whose `path` consists of the identifier of one of the two namespaces holding the data element, followed by the identifier of that data element.

## Expected results

1. The presentation of 'default_credential_A' in the `vp_token` has the following characteristics:
    1. The data element of the namespace named by the first component is disclosed, with its value being the one held in that namespace.
    2. The data element of the same identifier in the other namespace is not disclosed.
    3. No other data element is disclosed.
