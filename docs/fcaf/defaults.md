# Default items

The following sections define the SUT configurations, credentials, and trust anchors used throughout the test case specifications.
These definitions are intentionally logical rather than physical: they describe the required structures and characteristics, but not specific values. The tester or test tooling supplies concrete values for test execution.

## Default configurations

The following properties are defined for a SUT, specifically an EUDI Wallet Unit. The SUT is assumed to have these properties when the default configuration is used.

### `default_configuration_1`

| Property | Setting, contents, or value |
| --- | --- |
| App software | Installed on a mobile device. |
| App permissions | All relevant permissions are granted to the Wallet App in accordance with the Wallet Provider's instructions. |
| Peripherals and sensors | Any companion hardware is connected, and relevant sensors, such as NFC, BLE, or USB, are enabled, if applicable. |
| App personalisation | The App instance is personalised, has local authentication configured, and is registered with the Wallet Provider, if applicable. |
| WSCA/WSCD | The Wallet Unit's WSCA/WSCD is set up, linked to the Wallet Instance, and available for use. |
| App localisation | The App is configured to use a supported language. |
| EUDI Wallet state | Valid. In accordance with the EUDI Wallet specifications, the Wallet has a valid PID, is active, and has not been revoked. |
| Operating system and platform | The software of the underlying system, or test apparatus, is installed, configured, and ready for use. |
| Complementary software | Software such as a compliant browser, or user agent, is installed and ready for use. |
| Consent defaults | There is no preregistered consent for specific Relying Parties, Credentials, or Attributes. |
| Stored credentials | The Wallet Unit has been issued `default_credential_A`, `default_credential_B`, and `default_credential_C`, and these Credentials remain valid. |
| Network connectivity | Data connectivity is available and unrestricted. If filtering is applied for an isolated test network, all dependencies, such as DNS and NTP, are provided so that the SUT can operate without restriction. |

### `default_configuration_2`

As `default_configuration_1`, with one difference:

| Property | Setting, contents, or value |
| --- | --- |
| Stored credentials | The Wallet Unit has been issued `default_credential_Z` only, and this Credential remains valid. |

### `default_configuration_4`

As `default_configuration_1`, with one difference:

| Property | Setting, contents, or value |
| --- | --- |
| Stored credentials | The Wallet Unit has been issued `default_credential_A`, `default_credential_B`, `default_credential_C` and `default_credential_G`, and these Credentials remain valid. |

## Default issuers

One Attestation Provider is defined for each of `default_credential_A`, `default_credential_B` and `default_credential_C`. Every other default Credential names the one of them that issues it. Each is a distinct entity with its own identifier and signing keys, and, where a test needs the Wallet Unit to trust the issuer, it is trusted by the Wallet Unit, for example through the test trusted list or List of Trusted Entities (LoTE) the Wallet Unit is configured with (see Test trust establishment).

### `Issuer A`

Issues `default_credential_A`. Its JWT VC Issuer Metadata is `default_jwt_vc_issuer_metadata_A`.

### `Issuer B`

Issues `default_credential_B`.

### `Issuer C`

Issues `default_credential_C`.

## Default credentials

Unless a test case states a deviation, the SD-JWT VC variant of every default credential carries the issuer's signing certificate and its chain, excluding the trust anchor, in the `x5c` header parameter ([HAIP] clause 6.1.1, applied through [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-GEN-05); where the Credential is a QEAA or a PuB-EAA, the protected header also carries `x5u` and `x5t#S256` ([ETSI TS 119 472-1] QEAA-5.6.2-02 and PuB-EAA-5.6.3-02). The mdoc variant carries the MSO signing certificate in the `x5chain` element of the `IssuerAuth` header ([ISO/IEC 18013-5]). A Credential that deviates from this is a named default item (`default_credential_F`), never an unnamed variation in a test step.

### `default_credential_A`

A Credential, specifically an EAA, in both mdoc and SD-JWT VC format. The Credential is issued by `Issuer A`. It may be any type of Credential, identified by an mdoc `doctype` or an SD-JWT VC `vct`.

The Credential has at least the following Attributes:

| Attribute | Type | Value |
| --- | --- | --- |
| `attribute_A` | numerical | positive number |
| `attribute_B` | string | non-empty string consisting of Latin-1 characters, with a maximum length of 64 characters |
| `attribute_C` | date | valid date in the past |
| `attribute_E` | array | at least two elements, each a non-empty string |
| `attribute_F` | object | at least two properties, each with a non-empty string as value |
| `attribute_G` | array | at least two elements, each an object whose properties have a non-empty string as value; one property is present in every object, and another property is present in at least one but not all of the objects |
| `attribute_H` | array | at least two elements, each an array of non-empty strings; the arrays have different lengths, and each has at least one element |

In the SD-JWT VC variant every Attribute is a top-level claim. `attribute_A`, `attribute_B` and `attribute_C`, each element of `attribute_E`, each property of `attribute_F`, each property of the objects in `attribute_G` and each element of the arrays in `attribute_H` are selectively disclosable; `attribute_E`, `attribute_F`, `attribute_G` with its objects and `attribute_H` with its arrays themselves are not.

In the mdoc variant the Attributes are data elements of one namespace. A second namespace of the Credential holds a data element with the identifier of `attribute_A` and a different value.

The Credential carries status information that refers to a Token Status List: the `status` claim in the SD-JWT VC variant, and the `status` element of the MSO in the mdoc variant.

### `default_credential_B`

A Credential, specifically an EAA, in both mdoc and SD-JWT VC format, issued by `Issuer B`. It is of a type distinct from `default_credential_A`, identified by its own mdoc `doctype` or SD-JWT VC `vct`.

The Credential has at least the following Attributes:

| Attribute | Type | Value |
| --- | --- | --- |
| `attribute_A` | numerical | positive number, different from the value in `default_credential_A` |
| `attribute_B` | string | non-empty string consisting of Latin-1 characters, with a maximum length of 64 characters, different from the value in `default_credential_A` |
| `attribute_C` | date | valid date in the past |

### `default_credential_C`

A Credential, specifically an EAA, in both mdoc and SD-JWT VC format, issued by `Issuer C`. It is of a type distinct from `default_credential_A` and `default_credential_B`, identified by its own mdoc `doctype` or SD-JWT VC `vct`, and its presentation exceeds 8192 bytes.

The Credential has at least the following Attributes:

| Attribute | Type | Value |
| --- | --- | --- |
| `attribute_A` | numerical | positive number |
| `attribute_B` | string | non-empty string consisting of Latin-1 characters, with a maximum length of 64 characters |
| `attribute_L` | string | string of at least 8192 Latin-1 characters |

### `default_credential_E`

A Credential, specifically an EAA, in SD-JWT VC format only, issued by `Issuer A`, for test cases of SD-JWT VC Type Metadata. Its `vct` claim is an HTTPS URL under the tester's control that serves `default_type_metadata_A`, and it carries a `vct#integrity` claim matching that document. It has the Attributes of `default_credential_A`.

### `default_credential_F`

The SD-JWT VC variant of `default_credential_A`, issued by `Issuer A`, whose protected header carries no `x5c`, `x5u` or `x5t#S256` parameter; the Issuer's public key is published only through `default_jwt_vc_issuer_metadata_A`. It is not an EUDI-conformant PID or EAA ([HAIP] clause 6.1.1) and serves only the test cases of the JWT VC Issuer Metadata issuer signature mechanism ([SD-JWT VC] sections 3.5 and 5), whose relevancy is `EUDI_generic | EUDI_undefined`.

### `default_credential_G`

A second Credential of the same type as `default_credential_A` (same mdoc `doctype` or SD-JWT VC `vct`), in both mdoc and SD-JWT VC format, issued by `Issuer B` to the same Wallet Unit, with attribute values that differ from those of `default_credential_A`. It is held only in `default_configuration_4`.

The Credential has at least the following Attributes:

| Attribute | Type | Value |
| --- | --- | --- |
| `attribute_A` | numerical | positive number, different from the value in `default_credential_A` |
| `attribute_B` | string | non-empty string consisting of Latin-1 characters, with a maximum length of 64 characters, different from the value in `default_credential_A` |
| `attribute_C` | date | valid date in the past |

### `default_credential_Z`

A Credential, specifically an EAA, held in SD-JWT VC format only and issued by `Issuer A`, identified by its SD-JWT VC `vct`. It serves negative cases in which the Verifier requests it in the `ldp_vc` format, which the Wallet Unit does not support.

The Credential has at least the following Attributes:

| Attribute | Type | Value |
| --- | --- | --- |
| `attribute_A` | numerical | positive number |
| `attribute_B` | string | non-empty string consisting of Latin-1 characters, with a maximum length of 64 characters |
| `attribute_C` | date | valid date in the past |

## Test trust establishment

Tests are designed to run in a controlled environment. The FCAF assumes that this environment is separate from production and that all aspects of it can be controlled.
A separate environment is necessary to control which systems in the ecosystem are trusted. Functional testing includes tests with explicitly trusted and untrusted systems, as well as unsuccessful flows, or negative test cases, so control of trust relationships is essential. Production trust infrastructure cannot support this because its policies typically do not allow trust in test systems that intentionally produce incorrect data.
A controlled environment also prevents external changes from influencing or disrupting testing.

To establish trust for tests, and explicit non-trust for unsuccessful flows or negative tests, trusted lists, trust lists, and related certificate hierarchies are described below. As with Credentials, these are described logically or conceptually. Testers and test tools must supply specific instances of trust lists and certificates.
Specific tests rely on trusted lists or certificates. Those tests assume that the lists or certificates are loaded, are available for the SUT to download, or are otherwise configured. Managing and configuring the SUT's trust anchors is outside the scope of the FCAF.

### Trust anchors

The test environment has the trust anchors below. Each is a certification authority (CA) under the tester's control, apart from the trust anchor of the Wallet Provider, which the Wallet Provider supplies.

| Trust anchor | What chains to it | Trusted by |
| --- | --- | --- |
| Access certificate CA | The wallet-relying party access certificate (WRPAC) of the Verifier, and of each default issuer in its role as Credential Issuer. | The Wallet Unit |
| Registration certificate provider | The wallet-relying party registration certificate (WRPRC) of the Verifier. | The Wallet Unit |
| Trust anchor of each default issuer (see Default issuers) | The certificate with which the issuer signs its Credentials. | The Wallet Unit |
| Trust anchor of the Wallet Provider | The certificates with which the Wallet Provider signs the wallet unit attestations of the Wallet Unit. | The test systems that act as issuer |
| Untrusted CA | Certificates for negative test cases. | Neither the Wallet Unit nor the test systems |

The Wallet Unit learns its trust anchors in the form it supports, for example through a test trusted list or List of Trusted Entities (LoTE) that names the trust anchor and is signed with a key the Wallet Unit is configured to trust, or through a trust store that the tester loads.

### Certificate chains

A certificate chain of the test environment consists of the trust anchor and the end-entity certificate, with an intermediate CA between them where a test case names one. Where a signed object carries its chain depends on its format: a JWS, for example a signed request, an SD-JWT VC or a key attestation, carries it in the `x5c` header parameter, and an mdoc carries it in the `x5chain` element of the `IssuerAuth` header ([ISO/IEC 18013-5]). The `x5c` header parameter carries the chain without the trust anchor, as [HAIP] requires, unless a test case states that deviation.

### What "trusted" means in a test case

Unless a test case states a deviation:

- A WRPAC is valid, chains to the access certificate CA, and belongs to the party that signs with it.
- A WRPRC is valid and was issued by the registration certificate provider, and its `sub` field has the same value as the `organizationIdentifier` of the WRPAC of the same party.
- A request, a Credential, an attestation or metadata that a test case calls trusted has a signature that validates with a certificate chaining to the trust anchor of its kind.
- A certificate that a test case calls not trusted, or not traceable to a trusted CA, is self-signed or chains to the untrusted CA.

## Default presentation request

Unless a test case states a deviation, a request that the Verifier sends in a presentation using OpenID4VP is valid, comes from a Verifier that the Wallet Unit trusts (see Test trust establishment), and has the properties below. This is the request that a test case means by "a valid request", "a valid, trusted request" or "all required parameters with valid values". What a test case says about the request names the parameters it sets or varies; everything else is as defined here. As with Credentials, the request is described logically; the tester or the test tooling supplies the values.

### Request Object

The Request Object is a JWT that is signed with the private key of the Verifier's WRPAC and is not encrypted. Its JOSE header carries:

- `typ` with the value `oauth-authz-req+jwt` ([OpenID4VP] section 5);
- `alg` with the value `ES256` ([HAIP] section 7);
- `x5c` with the WRPAC as its first element, followed by its certificate path up to, but excluding, the trust anchor ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-01 and OIDFVP-HAIP-REDIRECTS_RO-02; [HAIP] section 5; [OpenID4VP] section 5.9.3);
- in a presentation via Redirects, `iat` with the time at which the request was signed ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS_RO-03).

Its payload has the following parameters:

| Parameter | Value |
| --- | --- |
| `client_id` | The Client Identifier Prefix `x509_hash`, a colon, and the base64url-encoded SHA-256 hash of the DER-encoded WRPAC ([HAIP] section 5; [OpenID4VP] section 5.9.3; [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-23). |
| `response_type` | `vp_token` ([HAIP] section 5). |
| `response_mode` | `direct_post.jwt` ([HAIP] section 5.1). |
| `response_uri` | An HTTPS URL of the Verifier ([OpenID4VP] section 8.2). |
| `nonce` | A fresh, cryptographically random value with at least 128 bits of entropy, consisting of ASCII URL safe characters ([OpenID4VP] section 5.2). |
| `state` | A fresh value consisting of ASCII URL safe characters ([OpenID4VP] section 5.2). |
| `aud` | `https://self-issued.me/v2`. Where the Wallet Unit sent `wallet_metadata` with an `issuer` value in its request to the Request URI, that value ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-22; [OpenID4VP] section 5.8). |
| `dcql_query` | The DCQL query of the test case, completed as defined under "DCQL query" below ([HAIP] section 5; [OpenID4VP] section 5.1). |
| `client_metadata` | The Verifier metadata defined below ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-18). |
| `verifier_info` | An array with one object that has `format` with the value `registration_cert`, `data` with the WRPRC of the Verifier, and no `credential_ids` ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-01 and OIDFVP-HAIP-COMMON-REQ-RO-13 to OIDFVP-HAIP-COMMON-REQ-RO-16). |
| `wallet_nonce` | Only where the Wallet Unit sent a `wallet_nonce` in its request to the Request URI: that value ([OpenID4VP] section 5.10). |

It has no other parameter: no `iss`, no `scope`, no `redirect_uri`, no `transaction_data`, and none that no specification defines.

### Verifier metadata

The `client_metadata` parameter is a JSON object with the following members and no other:

| Member | Value |
| --- | --- |
| `jwks` | A JWK Set with one public key that the Verifier created for this request: `kty` `EC`, `crv` `P-256`, `use` `enc`, `alg` `ECDH-ES`, and a `kid` ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-COMMON-REQ-RO-19 to OIDFVP-HAIP-COMMON-REQ-RO-21; [HAIP] section 5; [OpenID4VP] sections 5.1 and 8.3). |
| `encrypted_response_enc_values_supported` | An array with `A128GCM` and `A256GCM` ([HAIP] section 5). |
| `vp_formats_supported` | An object that has the Credential Format Identifier of each format that the DCQL query asks for as a name (`dc+sd-jwt`, `mso_mdoc`). Each value is an object; where it lists algorithms, those of the requested Credentials are among them ([OpenID4VP] sections 11.1, B.2.2 and B.3.4). |

### Registration certificate

The WRPRC in `verifier_info` is valid and trusted as defined under Test trust establishment. In addition:

- The `data` value is the registration certificate in JWT format, without a further base64url encoding, as read in the erratum "ETSI TS 119 472-2 v1.2.1 (2026-03) and ETSI TS 119 472-3 v1.1.1 (2026-03) - Format and encoding of the registration certificate in the `verifier_info`, `euWrprc` and `issuer_info` elements" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694).
- It passes the checks read in the erratum "ETSI TS 119 475 v1.2.1 (2026-03) - Validation of the wallet-relying party registration certificate (WRPRC)" (https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705). Among them: it is signed with ECDSA on P-256, P-384 or P-521, it is neither expired nor revoked, its entitlement is one of [ETSI TS 119 475] annex A.2, and it contains the `credentials` and `purpose` elements.
- Its `credentials` element covers every Credential and every claim that the request asks for, and it does not contain an `intermediary` field.

### Presentation via Redirects

In a presentation via Redirects the Verifier passes the request by reference, in the same-device flow ([HAIP] section 5.1):

- The link that invokes the Wallet Unit uses the custom URL scheme `eu-eaap://` ([CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-03). It carries `client_id`, with the same value as in the Request Object, and `request_uri`, an HTTPS URL of the Verifier that cannot be guessed. It carries no `request_uri_method`.
- The Request URI is served over TLS with a server certificate that the Wallet Unit trusts. It answers the request of the Wallet Unit with HTTP status `200`, the content type `application/oauth-authz-req+jwt` and the Request Object as body ([OpenID4VP] section 5.10.1; [RFC9101] sections 5.2 and 8).
- The Response URI answers the HTTP POST request of the Wallet Unit with HTTP status `200`, the content type `application/json` and a JSON object that contains `redirect_uri`: an absolute URI of the Verifier that includes a fresh, cryptographically random value of at least 128 bits ([OpenID4VP] section 8.2; [HAIP] section 5.1).

### Presentation via the W3C Digital Credentials API

In a presentation via the W3C Digital Credentials API or an equivalent platform API the request is a signed request: the exchange protocol value is `openid4vp-v1-signed`, and the `request` member of the data that is passed to the API holds the Request Object in JWS Compact Serialization ([HAIP] section 5.2; [OpenID4VP] sections A.1 and A.3.2.1). The Request Object is the one defined above, with these differences ([OpenID4VP] section A.2):

| Parameter | Value |
| --- | --- |
| `response_mode` | `dc_api.jwt` ([HAIP] section 5.2). |
| `expected_origins` | An array with the Origin of the Verifier that makes the request. |
| `aud` | `https://self-issued.me/v2`. |
| `response_uri`, `state`, `wallet_nonce` | Not present. |

Its JOSE header has no `iat`. A multi-signed request (`openid4vp-v1-multisigned`) is used only where a test case says so; it carries `client_id` and `verifier_info` in the protected header of each signature object and every other parameter in the payload ([OpenID4VP] section A.3.2.2).

### DCQL query

Where a test case lists the properties of a Credential Query, the Credential Query has these properties, an `id`, and no other. Where a test case does not describe the DCQL query, or names only the Credential and the claims it asks for, the query has one Credential Query for each requested Credential and no `credential_sets`, and each Credential Query has:

| Property | Value |
| --- | --- |
| `id` | A non-empty string of alphanumeric characters, underscores or hyphens that no other Credential Query of the request has ([OpenID4VP] section 6.1). |
| `format` | `dc+sd-jwt` for a Credential in SD-JWT VC format, `mso_mdoc` for a Credential in mdoc format ([HAIP] sections 5.3.1 and 5.3.2). |
| `meta` | For `dc+sd-jwt` an object with `vct_values`, an array with the type of the requested Credential. For `mso_mdoc` an object with `doctype_value`, the document type of the requested Credential ([OpenID4VP] sections B.3.5 and B.2.3). |
| `claims` | One Claims Query for each claim that the test case names, each with a `path` that addresses the claim ([OpenID4VP] sections 6.3 and 7). Where the test case names no claim, at least one Claims Query for an Attribute of the requested Credential; where it asks for all claims or all data elements, one for each Attribute. No claim is addressed twice. |

The Credential Query has no other property: no `multiple`, no `require_cryptographic_holder_binding`, no `trusted_authorities` and no `claim_sets`. A Claims Query has no `values`.

## Default metadata documents

The documents below are served by the test apparatus with HTTP status `200` and content type `application/json`; [SD-JWT VC] section 6.3.1 itself requires only that the response to the GET is a JSON object as defined in its section 6.2. As with Credentials, they are described logically; the tester supplies the URLs and values.

### `default_type_metadata_A`

The SD-JWT VC Type Metadata document of `default_credential_E`, served at the `vct` URL of that Credential.

| Member | Value |
| --- | --- |
| `vct` | identical to the `vct` claim of `default_credential_E` |
| `display` | an array with one object: `locale` a supported language tag, `name` a non-empty string |
| `claims` | an array with one object per Attribute of `default_credential_E`: `path` addressing the Attribute, `display` with `locale` and `label` |

### `default_type_metadata_B`

An SD-JWT VC Type Metadata document that extends `default_type_metadata_A`, served at its own HTTPS URL under the tester's control. A `default_credential_E` of this type carries that URL in its `vct` claim and a matching `vct#integrity` claim.

| Member | Value |
| --- | --- |
| `vct` | the URL at which this document is served |
| `extends` | the `vct` of `default_type_metadata_A` |
| `extends#integrity` | the integrity metadata of `default_type_metadata_A` |

### `default_type_metadata_C`

As `default_type_metadata_B`, but extending `default_type_metadata_B`: its `extends` is the `vct` of `default_type_metadata_B` and its `extends#integrity` the integrity metadata of that document.

### `default_jwt_vc_issuer_metadata_A`

The JWT VC Issuer Metadata configuration of `Issuer A`, served at the location formed by inserting `/.well-known/jwt-vc-issuer` between the host component and the path component of the `iss` claim of Issuer A's SD-JWT VCs. `default_credential_F` relies on it.

| Member | Value |
| --- | --- |
| `issuer` | identical to the `iss` claim of the SD-JWT VC |
| `jwks` | a JWK Set containing the public key that verifies Issuer A's signature, with a `kid` |

### `default_jwt_vc_issuer_metadata_B`

A variant of `default_jwt_vc_issuer_metadata_A` for test cases in which the Issuer publishes its key by reference. Where a test case names it, `Issuer A` serves it at the same location in place of `default_jwt_vc_issuer_metadata_A`. It carries no `jwks` member.

| Member | Value |
| --- | --- |
| `issuer` | identical to the `iss` claim of the SD-JWT VC |
| `jwks_uri` | an HTTPS URL under the tester's control that serves a JWK Set containing the public key that verifies Issuer A's signature, with a `kid` |
