# FCAF changelog

Changes to the FCAF test-case content under `docs/fcaf/`. Framework and site changes (build,
MkDocs configuration, styling, templates) are kept separately in the
[framework changelog](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/site/CHANGELOG.md).

This file is stage-specific: each maturity stage keeps its own copy on its branch and records what
is in that stage, newest first. Entries are grouped under the beta version tag they were released in.

## [v0.1.0-beta.1] - 2026-12-17

First beta version. It contains the test cases of the latest draft that have been reviewed: the reference test cases of the two baseline lists and the test cases added through a review since October 2026.

### Promoted

- 339 test cases from the latest draft (`submitted`):
    - 142 Relying Party (WS_RP) test cases on presentation: Interaction (38), Message Structure (72), Security Mechanisms (31) and Use Cases (1). 62 of them are reference test cases of the baseline list.
    - 186 Attestation Provider (WS_AP) test cases on issuance: Interaction (31), Message Structure (125), Security Mechanisms (27) and Use Cases (3). 66 of them are reference test cases of the baseline list.
    - 11 shared test cases for JSON, JWS and JWE (`Shared_JSON`, `Shared_JWT_JWS`, `Shared_JWT_JWE`), which the baseline test cases invoke.
- The pages that the test cases rely on: the methodology, the page on using the FCAF, the defaults, the Implementation Conformance Statement (ICS) with the list of technologies, the reference catalogue, the terminology, the two baseline lists and the page on testing ISO mdoc presentation.

### Not in this version

- The test cases of the latest draft that have not been reviewed yet (474). They stay in the latest draft until they are reviewed or replaced.
- Three reviewed test cases that depend on an open question on the registration certificate: `WS_RP_SM_TrustMechanisms_101b_UF`, `WS_RP_SM_TrustMechanisms_101c_UF` and `WS_RP_MS_ProtocolMessages_180`. They stay in the latest draft, and the Relying Party baseline list of this version names 62 of its 64 test cases.
