# Contributing to Dellfinch AI Open ERP

Welcome! This is a public project and English-language AI software development training initiative of Dellfinch AI Technologies LLP. Contributions can include requirements, design, documentation, localization, testing, bug reports and code.

## Before starting

- Read [README](README.md), [product scope](docs/PRODUCT_SCOPE.md), [roadmap](ROADMAP.md), [governance](GOVERNANCE.md), [code of conduct](CODE_OF_CONDUCT.md), and [AGENTS.md](AGENTS.md).
- Search existing [issues](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/issues). Ask a maintainer to confirm scope and avoid duplicate work.
- For larger changes, obtain agreement on requirements, architecture decision and acceptance criteria before coding. The project is still in planning; do not start production implementation of unapproved modules or unapproved technology choices.
- Read the [contributor onboarding guide](docs/CONTRIBUTOR_ONBOARDING.md).

## Contribution workflow

1. Open or comment on a suitable issue; describe what you will contribute.
2. Fork the public repository to your GitHub account. Clone your fork and set the official repository as upstream.
3. Create a focused branch from current upstream main (for example, `docs/123-contributor-guide` or `feature/123-currency-master`).
4. Make the smallest complete change that solves the agreed issue. Use English, maintain project conventions, add or update tests and document relevant decisions.
5. Run the applicable checks locally; report actual results and unresolved gaps. Use synthetic data and include safe screenshots only when helpful.
6. Push to your fork and open a pull request targeting the official main branch. Link the issue. Complete the PR template.
7. Respond to review feedback on the same branch. Keep changes within scope.
8. A maintainer may approve, request changes, decline or defer. Only a maintainer with authorized merge access can integrate work. An open or approved PR by itself is not a release.

## Quality and safety

Changes to accounting, inventory, currency, tax, clinical, pharmaceutical or security behavior require appropriate domain review and supporting evidence. Include reconciliation, rollback/reversal, concurrency and permission tests where relevant. No unsupported compliance claims. Do not merge unresolved critical/high-risk findings or failed required checks.

AI-assisted contributions are welcome. You remain responsible for reviewing the output, validating behavior, identifying relevant third-party sources and disclosing AI assistance where relevant. Do not submit generated code you cannot explain or test.

## Rights and confidentiality

Submit only work you have the right to contribute under the repository's existing [license](LICENSE); identify applicable third-party licenses and attribution. Do not publish proprietary code, patient records, production/customer data, credentials, unapproved logos or private information. Follow [SECURITY.md](SECURITY.md) for private vulnerability reporting.

No extra copyright assignment, CLA or trademark permissions are imposed by this guide. Any formal contribution/legal policy requires project-owner review. Recognition is described in [Contributor recognition](docs/CONTRIBUTOR_RECOGNITION.md).
