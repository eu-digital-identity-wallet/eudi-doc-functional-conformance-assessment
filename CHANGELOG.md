# Changelog

This is the **framework & site** changelog: build/CI, MkDocs configuration, styling, templates,
governance and other scaffolding outside `docs/fcaf/`.

Test-case content is tracked separately, in a changelog **per maturity stage**. Each one lives on
its own branch, because `site` carries no `docs/fcaf`:

- [`submitted`](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/submitted/docs/fcaf/CHANGELOG.md) - rolling latest draft
- [`reviewed`](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/reviewed/docs/fcaf/CHANGELOG.md) - beta
- [`rc`](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/rc/docs/fcaf/CHANGELOG.md) - release candidate
- [`main`](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/main/docs/fcaf/CHANGELOG.md) - released baseline

Unversioned, newest first. Release versioning lives only in the FCAF changelog.

- Add an Implementations page, on which organisations that have implemented the test cases of an FCAF version declare it with a pull request against `site`, in full or for parts of the version (technologies of the ICS, ISO mdoc). An entry is one row of a table with the organisation, its role, the implemented versions, the scope and a description of at most 80 words. The entries are self-declarations, are not verified and are listed in alphabetical order; a disclaimer at the top of the page says that an entry is not an endorsement or a certification. The page describes how to open the pull request. The README invites early implementations of beta versions.
- Drop the sentence on pilot testing from the list of stages on the home page. What the baseline test cases can be used for is said on the roadmap page.
- Describe the reviewed (beta) stage by what it is: technically correct against the applicable specifications, profiles and Implementing Regulations, internally consistent and implementable as black-box tests, with partial coverage and not yet validated through implementation. A release candidate is complete for its declared scope. The home page, the contribution guide and the README say the same, and the home page now says of the reviewed stage, no longer of the submitted stage, that selected content such as the baseline test cases may be used for pilot testing. The indicative roadmap says that the first beta release is published and that the next larger beta release is planned for the first quarter of 2027; the contribution guide points to the roadmap for the timing.
- Render the list of version stages on the home page as a nested list. The points under beta, release candidate and released baseline were shown as running text, because they were indented by two spaces where the site needs four. The home page also says now that `reviewed` carries a content changelog.
- Report four gaps in how a test case cites the regulation behind it, as warnings of the format guard: an ETSI TS 119 472 item without the CIR item whose annex applies it (FC105), a requirement identifier that stands on the ETSI line only (FC106), an ETSI TS 119 472 item cited by clause without a requirement identifier (FC107), and a CIR item without the article of its main part, which names the Wallet function the test case checks (FC108).
- Accept "This is the case." as an expected result wording; the guard no longer reports it (FC043 retired).
- Include the shared test cases (`Shared_*.md` under `suts/shared/`) in the format guard. Their ID follows its own convention, `Shared_Family_nn`, checked as FC015, and the EUDI anchor check does not apply to them because the anchor sits in the invoking test case.
- Update the indicative roadmap: the baseline test cases and the ICS references to ISO/IEC TS 18013-6 are usable for pilot testing at the submitted stage, a beta release follows once the public feedback on them is processed, the release candidate is targeted for the first quarter of 2027, and the timeline diagram is dropped. The home page says the same about submitted content.
- Check that protocol and data element identifiers are written in backticks rather than in quotes or bare, recognised by shape with test case identifiers excluded, and repair the quoted ones under `--fix`.
- Promote the test case checks whose backlog is cleared to blocking: section order and names, defaults resolution, final newline, invisible characters and indentation tabs.
- Add a structural guard for test cases (`tools/fcaf_lint.py`) and the reusable workflow that runs it on pull requests touching `docs/fcaf`. Enforcement is staged: a check blocks only once its backlog is cleared, everything else is reported as a counted warning.
- Build the PDF from the content-owned FCAF navigation and render numbered Preconditions with alphabetic markers on the website and in the PDF.
- Fix mermaid diagram rendering on the deployed (mike) site: load the runtime from a self-hosted, page-relative script so it resolves under every version alias, instead of Material's built-in loader whose absolute URL 404s under versioned paths.
- Point both the `latest` and `latest-draft` site aliases at the submitted draft.
- Switch the Architecture and reference framework nav link to the ARF `/about/` page, for coherence with the ARF deployment.
- Streamline this framework (non-FCAF) changelog: drop versioning, keep a flat newest-first list.
- Adopt the shared EUDI Wallet documentation theme.
- Clean up the test-suite navigation so it no longer lists every test case and its sub-headings.
- Render aggregated test cases as separate, legible cards.
- Render Preconditions as an A./B./C. list; minor list and backtick formatting fixes.
- Fix PDF generation of `include-markdown` content and ICS table rendering.
- Update roadmap, governance model and issue templates.
- Embed functional conformance into eudi.dev.
- Align terminology for EUDI actors with the Regulation.
- Add the EUDI relevancy section to the test template.
- Fix CI release and PDF/website generation workflows.
- Initial version.
