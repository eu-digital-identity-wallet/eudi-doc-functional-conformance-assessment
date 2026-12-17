# EUDI Wallet Implementation Conformance Statement (ICS)

This is the general Implementation Conformance Statement (ICS) form for EUDI Wallet
implementations under test. Before testing starts, the implementer completes the `value`
column to declare the capabilities and profiles the implementation under test supports. It
follows the same approach as the ICS of ISO/IEC TS 18013-6:2025 (Annex B), which the FCAF
already applies to ISO mdoc proximity presentation in
[Testing ISO mdoc presentation](suts/wallet_solution/relying_party/testsuite_isomdoc.md):
numbered capability statements, a value column for the implementer, and an EUDI-wallet
column stating the constraint the EUDI framework imposes on the answer.

The ICS is used in conformance assessment as follows:

- Each test case states its capability/profile conditions in `## Profile applicability`.
  Test selection compares those conditions with the answers declared in this ICS: a test
  case is selected when the declared capabilities satisfy those conditions. A test case
  whose `Profile applicability` is `None` applies to all implementations and needs no
  ICS entry.

- A test case that applies only to implementations without a capability states the negated ICS item in `## Profile applicability`, for example "Wallet does not support the Request URI Method `post`.". It is selected when that ICS item is answered with No. The ICS has no item for the negation.

- The EUDI-wallet column states the constraint that the European Digital Identity
  framework (Regulation (EU) No 910/2014 and its Implementing Regulations, including the
  standards they make binding) imposes on the declared value, together with the source of the
  constraint. Options struck through are prohibited for EUDI-Wallets; `Yes/~~No~~` marks
  capabilities that every EUDI Wallet must declare.

- `TBD`, `TODO` and empty cells appear only in rows that are not settled yet; treat such a capability as unconstrained for test selection until the row is settled. New rows never carry `TBD` or an empty cell: they state the relevancy label (`EUDI_required`, `EUDI_optional` or `EUDI_undefined`) with the controlling clause, or `None` when the EUDI framework imposes no constraint on the answer.

The ISO mdoc proximity capabilities (device engagement, device retrieval, session
encryption curves, reader authentication) are declared in the
[ISO mdoc ICS](suts/wallet_solution/relying_party/testsuite_isomdoc.md) and are not
repeated here.

This list is non-exhaustive. It covers only items for which test coverage has been defined in the FCAF.

Items with the ID `N/A` are surrogate ICS items. They are mandatory for EUDI Wallets and can be used to select relevant test cases through the Technology section.

## Generic

| ID | ICS item | Options | EUDI-wallet specifics |
| --- | --- | --- | --- |
| N/A | Wallet supports credentials in IETF SD-JWT VC format. | Yes/~~No~~ | EUDI\_required; [CIR 2024/2979 amended] Article 8 with Annex II ([ETSI TS 119 472-1] clause 5): wallet solutions shall support the usage of PID and EAAs issued in compliance with the listed standards, which include the SD-JWT VC format. |
| N/A | Wallet supports credentials in ISO/IEC 18013-5 mdoc format. | Yes/~~No~~ | EUDI\_required; [CIR 2024/2979 amended] Article 8 with Annex II ([ETSI TS 119 472-1] clause 6, ISO/IEC-mdoc format); for presentation additionally [CIR 2024/2982 amended] Annex II ([ETSI TS 119 472-2] clause 5.2, ISO/IEC 18013-SUPPORT-02: the EUDI Wallet shall meet the ISO/IEC-mdoc profile protocol requirements). |
| N/A | Wallet supports credential with key-binding | Yes/No | TBD |
| N/A | Wallet supports credential without key-binding | Yes/No | TBD |
| N/A | Wallet supports credential with revocation status information | Yes/No | TBD |
| N/A | Issuer uses compact serialization of SD-JWT and SD-JWT VC | Yes/No | TBD |
| N/A | Issuer uses JWS JSON serialization of SD-JWT and SD-JWT VC | Yes/No | TBD |

## Presentation-related capabilities

| ID | ICS item | Options | EUDI-wallet specifics |
| --- | --- | --- | --- |
| N/A | Wallet supports invocation through the custom URL scheme `eu-eaap://`. | Yes/~~No~~ | EUDI\_required; [ETSI TS 119 472-2] clause 6.4.1 (OIDFVP-HAIP-REDIRECTS-03), IA-bound via [CIR 2024/2982 amended] Annex II. |
| P.1 | Wallet supports invocation through the custom URL scheme `haip-vp://`. | Yes/No | |
| N/A | Wallet supports remote presentations using OpenID4VP (as profiled by HAIP and ETSI TS 119 472-2). | Yes/~~No~~ | EUDI\_required; [ETSI TS 119 472-2] clause 6.2 (OIDFVP-HAIP-SUPPORT-01), IA-bound via [CIR 2024/2982 amended] Annex II. |
| N/A | Wallet supports presentations via redirects (non-API mediated). | Yes/~~No~~ | EUDI\_required; [ETSI TS 119 472-2] clauses 6.2 and 6.4, IA-bound via [CIR 2024/2982 amended] Annex II. |
| N/A | Wallet supports the same-device presentation flow. | Yes/~~No~~ | EUDI\_required; [HAIP] clause 5.1, applied through [ETSI TS 119 472-2] clause 6.4.1 (OIDFVP-HAIP-REDIRECTS-01), requires Wallets to support the same-device flow. |
| N/A | Wallet supports cross-device presentation flows. | Yes/No | EUDI\_optional; [CIR 2024/2982 amended] Annex II, clause 6.2 (OIDFVP-HAIP-SUPPORT-03) says the Wallet should not support the redirects-based mechanism for cross-device flows, but its Note 3 states that implementing this mechanism should not trigger non-compliance. |
| N/A | Wallet supports presentations via the W3C Digital Credentials API (or equivalent platform API). | Yes/~~No~~ | EUDI\_required; [CIR 2024/2982 amended] Annex II, clause 4.3 (EAAP-API-GEN-01), requires a mediating API supporting both the HAIP 5.2 protocol and ISO/IEC 18013-7 Annex C. Failures caused by missing OS/browser support are non-conformities attributed to the platform (NOTE to EAAP-API-GEN-01). |
| P.2 | Wallet supports the Request URI Method `post`. | Yes/No | EUDI\_optional; [OpenID4VP] section 5 leaves the method to the Wallet (a Wallet that does not support it may continue with JAR); [HAIP], [ETSI TS 119 472-2] and [CIR 2024/2982 amended] Annex II do not profile it. |
| N/A | Wallet supports `response_mode=direct_post.jwt` (encrypted authorization responses). | Yes/~~No~~ | EUDI\_required for redirects; [HAIP] clause 5.1 requires `direct_post.jwt`, applied through [ETSI TS 119 472-2] clause 6.4.1 (OIDFVP-HAIP-REDIRECTS-01) and [CIR 2024/2982 amended] Annex II. |
| P.5 | Wallet supports `A128GCM` as the JWE `enc` of encrypted Authorization Responses. | Yes/No | EUDI\_optional; [HAIP] clause 5 (Wallets MUST support A128GCM or A256GCM, or both), applied through [ETSI TS 119 472-2] clause 6.3.1 (OIDFVP-HAIP-GEN-01) and IA-bound via [CIR 2024/2982 amended] Annex II; at least one of P.5 and P.6 is Yes. |
| P.6 | Wallet supports `A256GCM` as the JWE `enc` of encrypted Authorization Responses. | Yes/No | EUDI\_optional; same basis as P.5; where both are supported, [HAIP] clause 5 says the Wallet should use A256GCM, which [ETSI TS 119 472-2] clause 6.3.1 (OIDFVP-HAIP-GEN-02) keeps optional. |
| P.7 | Wallet supports `PS384` (RSASSA-PSS using SHA-384 and MGF1 with SHA-384) for validating signed presentation requests. | Yes/No | EUDI\_optional; [HAIP] clause 7 sets `ES256` as the minimum for validating signed presentation requests and lets ecosystem profiles mandate further suites, applied through [ETSI TS 119 472-2] clause 6.3.1 (OIDFVP-HAIP-GEN-01) and IA-bound via [CIR 2024/2982 amended] Annex II; the CIR and [ETSI TS 119 472-2] mandate no further suite. |
| P.8 | Wallet includes a `wallet_nonce` in its request to the Request URI endpoint. | Yes/No | EUDI\_optional; [OpenID4VP] section 5.10 defines `wallet_nonce` as OPTIONAL; [HAIP], [ETSI TS 119 472-2] and [CIR 2024/2982 amended] Annex II do not profile it. |
| P.9 | Wallet supports the `transaction_data` request parameter. | Yes/No | EUDI\_optional; [OpenID4VP] section 8.4 foresees Wallets that do not support the parameter (they reject a request that includes it); [HAIP] and [ETSI TS 119 472-2] define no transaction data type. |
| P.10 | Wallet supports requesting presentations using `scope` values. | Yes/No | EUDI\_undefined; [OpenID4VP] section 5.5 leaves `scope` values to the Wallet; [HAIP] clause 5 requires the DCQL query of [OpenID4VP] section 6, applied through [ETSI TS 119 472-2] clause 6.3.1 (OIDFVP-HAIP-GEN-01) and IA-bound via [CIR 2024/2982 amended] Annex II, and does not address `scope` values. |
| P.11 | Wallet supports the Credential Format `ldp_vc`. | Yes/No | EUDI\_undefined; [CIR 2024/2979 amended] Article 8 with Annex II lists clauses 2 to 6 of [ETSI TS 119 472-1] (SD-JWT VC and mdoc), and [CIR 2024/2982 amended] Annex II applies clauses 4.1, 4.2, 5 and 6 of [ETSI TS 119 472-2]; no binding text addresses the W3C Verifiable Credentials formats of [OpenID4VP] Appendix B.1. |
| P.12 | Wallet supports cross-device presentation flows through the W3C Digital Credentials API or an equivalent platform API. | Yes/No | EUDI\_optional; [CIR 2024/2982 amended] Annex II makes the mediating API mandatory (OIDFVP-HAIP-SUPPORT-02, EAAP-API-GEN-01) and regulates cross-device flows that use it (OIDFVP-HAIP-ADD-API-05); it replaces the requirement of [ETSI TS 119 472-2] to support the cross-device flow (OIDFVP-HAIP-SUPPORT-03) with a recommendation on redirects, so no clause requires the Wallet to support a cross-device flow; [OpenID4VP] Appendix A leaves the transport between the devices to the platform. |
| P.13 | Wallet allows the user to approve a request whose registration certificate failed validation. | Yes/No | EUDI\_optional; [CIR 2024/2982 amended] Annex II (WRP-VALIDATION-03): the wallet provider determines whether and under which conditions failed validation checks may be bypassed by the wallet user. Where a Wallet allows it for some of the checks only, the information provided with the ICS names them. |
| P.14 | Wallet allows the user to continue after an overasking warning. | Yes/No | EUDI\_optional; [CIR 2024/2982 amended] Annex II (WRP-OVERASKING-03): the wallet provider determines whether the wallet user may continue despite the warning, whether only the registered subset may be disclosed, or whether the request is rejected. |
| P.15 | Wallet requires the Verifier to encrypt the Request Object. | Yes/No | EUDI\_optional; [OpenID4VP] section 5.10 foresees Wallets that require an encrypted Request Object (they pass their public encryption keys in `wallet_metadata`); [HAIP], [ETSI TS 119 472-2] and [CIR 2024/2982 amended] Annex II do not profile it. |

## Issuance-related capabilities

| ID | ICS item | Options | EUDI-wallet specifics |
| --- | --- | --- | --- |
| I.1 | Wallet supports invocation through the custom URL scheme `haip-vci://`. | Yes/No | |
| I.2 | Wallet uses the `jwt` proof type to convey a key attestation in Credential Requests. | Yes/No | EUDI\_optional; [CIR 2024/2979 amended] Annex Ib (TR\_KA-3): the wallet unit includes the key attestation in a proof of either type `jwt` or type `attestation`; at least one of I.2 and I.3 is Yes. |
| I.3 | Wallet uses the `attestation` proof type to convey a key attestation in Credential Requests. | Yes/No | EUDI\_optional; [CIR 2024/2979 amended] Annex Ib (TR\_KA-3): the wallet unit includes the key attestation in a proof of either type `jwt` or type `attestation`; at least one of I.2 and I.3 is Yes. |
| N/A | Wallet supports the Issuer initiated issuance flow. | Yes/~~No~~ | TODO |
| N/A | Wallet supports revocation checking via the Token Status List mechanism. | Yes/No | TBD |
| N/A | Wallet supports Credential Issuance using the Authorization Code Flow. | Yes/~~No~~ | EUDI\_required; [CIR 2024/2982 amended] Annex I applies [ETSI TS 119 472-3] clause 4.1 (GEN-REQ-4.1-03). |
| N/A | Wallet supports Credential Issuance using the Pre-Authorization Code Flow. | Yes/~~No~~ | EUDI\_required; [CIR 2024/2982 amended] Annex I applies [ETSI TS 119 472-3] clause 4.1 (GEN-REQ-4.1-03). |
| I.5 | Wallet supports retrieval of SD-JWT VC Type Metadata from a local cache. | Yes/No | EUDI\_optional; [SD-JWT VC] sections 6.3.4 (a Consumer MAY cache Type Metadata) and 10.4 (Consumers SHOULD implement a local cache); no EUDI clause. |
| I.10 | Wallet supports the JWT VC Issuer Metadata issuer signature mechanism. | Yes/No | EUDI\_undefined; not the EUDI mechanism: [HAIP] clause 6.1.1, applied through [CIR 2024/2982 amended] Annex II clause 6.3.1 (OIDFVP-HAIP-GEN-05), mandates X.509 certificate-based key resolution for Issuer, Wallet and Verifier and the x5c header in every SD-JWT VC, and [ETSI TS 119 472-1] clauses 5.6.2 and 5.6.3 require x5u and x5t#S256 on QEAA and PuB-EAA signatures (CIR 2024/2977 Annex section 4 for PID); no EUDI text addresses the JWT VC Issuer Metadata mechanism of [SD-JWT VC] section 3.5, so its applicability is at the Wallet's discretion. |
| I.15 | Wallet supports SVG rendering of SD-JWT VC Type Metadata templates. | Yes/No | EUDI\_optional; [SD-JWT VC] section 8.1.2 (the svg_templates rendering method is intended for applications that support SVG rendering); the SVG and PNG obligation of [HAIP] clause 4.1 concerns images in Credential Issuer metadata, not Type Metadata templates. |
| I.17 | Wallet retrieves SD-JWT VC Type Metadata from the URL in the vct claim. | Yes/No | EUDI\_optional; [SD-JWT VC] section 6.3.1 (Type Metadata MAY be retrieved from an HTTPS vct URL); no clause of [CIR 2024/2979 amended] Annex II or [ETSI TS 119 472-1] requires Wallet-side retrieval. |
| I.18 | Wallet applies the Cache-Control header to cached SD-JWT VC Type Metadata regardless of integrity protection. | Yes/No | EUDI\_optional; [SD-JWT VC] section 6.3.4 (with an integrity hash the Consumer MAY treat the document as static and cache it indefinitely, so applying the Cache-Control header instead is permitted); no EUDI clause. |
| I.20 | Wallet requires SD-JWT VC Type Metadata to accept an SD-JWT VC. | Yes/No | EUDI\_optional; [SD-JWT VC] section 6.3.1 (Type Metadata MAY be retrieved from an HTTPS vct URL), so whether a Wallet makes the acceptance of an SD-JWT VC depend on its Type Metadata is the Wallet's policy; no clause of [CIR 2024/2979 amended] Annex II or [ETSI TS 119 472-1] requires the Wallet to process Type Metadata. |
| I.21 | Wallet displays SD-JWT VCs with the display metadata of SD-JWT VC Type Metadata. | Yes/No | EUDI\_optional; [SD-JWT VC] sections 6, 8, 8.1.1 and 9.2 (Wallets can use the Type Metadata to display the credential: name and description of the type, the rendering method simple and the labels and descriptions of the claims); no clause of [CIR 2024/2979 amended] Annex II or [ETSI TS 119 472-1] requires a Wallet to display a credential by its Type Metadata. |
| I.23 | Maximum size of a data URI claim value in an SD-JWT VC that the Wallet processes. | Size in bytes/No limit | None; [SD-JWT VC] section 10.8 recommends reasonable size and content limits for data URIs and names no value, and no clause of [CIR 2024/2979 amended] Annex II or [ETSI TS 119 472-1] names one. |
| I.24 | Wallet supports an alternative method for retrieving SD-JWT VC Type Metadata. | Yes/No | EUDI\_optional; [SD-JWT VC] sections 6.3.2 (a Consumer MAY use a registry) and 6.3.3 (Ecosystems MAY define additional methods); no clause of [CIR 2024/2979 amended] Annex II or [ETSI TS 119 472-1] requires Wallet-side Type Metadata retrieval; the catalogue of attestation schemes under CIR 2025/1569 Article 8 has not been checked for an obligation. |

## Technologies

Within the test cases, the Technology section lists the technologies that apply to the test case.
Unlike the Implementation Conformance Statement, the Technology section can list technologies that are mandatory for the subject under test to support.
Its goal is to let the tester search and select groups of test cases that belong to a certain technology.

| ID | Technology |
| --- | --- |
| T.1 | Credential in SD-JWT VC format |
| T.2 | Credential in mdoc format |
| T.3 | Credential in W3C VC format |
| T.4 | Credential with Key Binding |
| T.5 | Credential with revocation status information |
| T.6 | Credential with revocation status information in Token Status List Format |
| T.7 | Presentation using OpenID4VP |
| T.8 | Presentation via Redirects |
| T.9 | Presentation via the W3C Digital Credentials API or equivalent platform API |
| T.10 | Same-device flow |
| T.11 | Encrypted response ('direct_post.jwt') |
| T.12 | WRPRC |
| T.13 | Issuance via Redirects |
| T.14 | Wallet supports invocation through the custom URL scheme `eu-eaa-offer://` |
| T.15 | Credential Issuance using the Authorization Code Flow |
| T.16 | OpenID4VCI Credential Endpoint requests |
| T.17 | OpenID4VCI Credential Endpoint response handling |
| T.18 | OpenID4VCI Credential Endpoint error-response handling |
