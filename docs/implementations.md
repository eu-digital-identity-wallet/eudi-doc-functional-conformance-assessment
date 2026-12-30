# Implementations

This page lists organisations that have implemented the test cases of a version of the Functional Conformance Assessment Framework (FCAF), in full or in part: test labs, test tool providers and others.

!!! warning "Disclaimer"

    **The entries are self-declarations and are not verified.** Every entry is declared by the organisation named in it, and that organisation is responsible for its content. Nobody has verified the entries: not the European Commission, not the maintainers of the FCAF, and no one else.

    **An entry is not an endorsement by the European Commission.** An entry does not mean that the European Commission, or anyone else involved in the FCAF, endorses, recommends, approves, accredits or certifies an organisation, a product or a service.

    **The entries are listed in alphabetical order.** The order follows the names of the organisations. It is not a ranking and expresses no preference.

    **An entry says nothing about wallets.** It says that the organisation has implemented the test cases of the stated versions in the stated scope. It does not say that the implementation is complete or correct, and it does not say that any wallet passes the test cases or is certified.

    **The list is not complete.** It shows the organisations that have declared an implementation. Other implementations may exist.

    **Links lead to external pages.** The European Commission is not responsible for the content of the pages that the entries link to.

The entries show which parts of a version have been implemented independently of each other.

## How to declare an implementation

An organisation declares its implementation with a pull request that adds one row to the table under [Declared implementations](#declared-implementations). The pull request goes against the `site` branch of the repository [eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment). The table is in the file `docs/implementations.md`, and that file exists on `site` only. The branches `submitted`, `reviewed`, `rc` and `main` carry the test cases and are not the place for a declaration.

The declaration is made by a person who is entitled to make it for the organisation, and the pull request says so.

### What a row contains

There is one row per organisation.

| Column | What to write |
| --- | --- |
| Organisation | The name of the organisation. The name may link to a public page about the implementation. |
| Role | `test lab`, `test tool provider`, `wallet provider (in-house testing)` or `other`. |
| Implemented version(s) | The release tag of the FCAF version that is implemented, from `v0.1.0-beta.1` on. Where the implementation covers more than one version, list them separated by commas, the latest first. The versions are listed under [Releases](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/releases). |
| Scope | `all` for every test case of the version, or the parts implemented: the IDs of the technologies listed in the section [Technologies](fcaf/ics.md#technologies) of the ICS of that version, for example `T.1, T.7, T.8, T.11`, and `ISO mdoc` where the test cases of ISO/IEC TS 18013-6 selected on the page [Testing ISO mdoc presentation](fcaf/suts/wallet_solution/relying_party/testsuite_isomdoc.md) are implemented. Where more than one version is listed, the scope is that of the latest one. |
| Description | At most 80 words, in English: what the implementation is, for example a test tool, a test service or an in-house test suite, and who can use it. The description is factual. It does not claim a certification, an approval or an endorsement, and it does not claim that a wallet passes the test cases. |

Copy this row and replace its content. The row is a single line of the file:

```markdown
| [Name of the organisation](https://example.org/fcaf) | test lab | `v0.1.0-beta.1` | T.1, T.7, T.8, T.11 | A description of the implementation in at most 80 words. |
```

Put the row at its place in the alphabetical order of the organisation names.

New FCAF versions are released regularly, and the column "Implemented version(s)" shows which versions an implementation covers. When you implement a later version, open a pull request that updates the versions and the scope in your row.

### How to open the pull request

In the browser, without any local tool:

1. Sign in to GitHub and open the [edit link](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/edit/site/docs/implementations.md) of this page. If you have no write access to the repository, GitHub asks you to fork it first. The editor then opens on your fork.
2. Add your row to the table under "Declared implementations".
3. Commit the change. GitHub then offers to create the pull request.
4. Before you create it, check the base: the base repository is `eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment` and the base branch is `site`.
5. Use the title `Declare implementation: <name of the organisation>`. In the text of the pull request, tick the box that names `site` as the base branch, and state that you make the declaration for the organisation.

With git: fork the repository, clone your fork and create a branch from `site`.

```text
git clone https://github.com/<your account>/eudi-doc-functional-conformance-assessment.git
cd eudi-doc-functional-conformance-assessment
git switch -c declare-implementation origin/site
```

Edit `docs/implementations.md`, then commit and push the branch.

```text
git add docs/implementations.md
git commit -m "Declare implementation: <name of the organisation>"
git push -u origin declare-implementation
```

Open the pull request from this branch, with `site` as the base branch, and use the title and the text described in step 5 above.

### After the pull request

A maintainer checks the form of the row: the columns, the length and the tone of the description, and the alphabetical place. Whether the declaration is correct is not checked. The row shows on this page after the pull request is merged.

To correct or withdraw an entry, open a pull request that changes or removes your row.

If you prefer not to be named, declare the implementation through the established coordination channels associated with the FCAF work instead of a pull request. It is then listed as "Not named" at the end of the table, with its role, versions and scope.

## Declared implementations

The rows are in alphabetical order of the organisation names. Every row is a self-declaration and is not verified; the disclaimer at the top of this page applies.

| Organisation | Role | Implemented version(s) | Scope | Description |
| --- | --- | --- | --- | --- |
| [Credimi.io](https://credimi.io/pages/how-credimi-implements-fcaf) | test tool provider | `v0.1.0-beta.1` | T.1, T.2, T.4, T.5, T.6, T.7, T.8, T.9, T.10, T.11, T.13, T.14, T.15, T.16, T.17, T.18 | Credimi is an automated FCAF testing service for EUDI Wallet implementations. Wallet developers and test laboratories can run selected Wallet Unit test cases on physical devices, emulators and simulators. Credimi records per-test verdicts and provides PDF and JSON reports linked to execution evidence. |
