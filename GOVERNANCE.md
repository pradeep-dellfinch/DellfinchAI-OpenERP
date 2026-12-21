# Project governance

**Project:** Dellfinch AI Open ERP  
**Project initiative and ownership:** Dellfinch AI Technologies LLP  
**Official repository:** pradeep-dellfinch/DellfinchAI-OpenERP

## Roles and decision authority

| Role | Responsibility |
| --- | --- |
| Project owner | Strategic direction, official identity, governance and release policy |
| Repository administrator | Repository settings, access, security policies and maintainership |
| Core maintainer | Shared architecture, integration, review, acceptance and releases |
| Module maintainer | Approved domain specifications, technical review and module coordination |
| Domain expert | Evidence-based financial, healthcare, pharmaceutical or regulatory recommendations |
| Contributor | Scoped issues, documentation, design, code, tests and feedback |
| Community participant | Questions, ideas, feedback and learning |

The current repository owner account is `@pradeep-dellfinch`. See [MAINTAINERS.md](MAINTAINERS.md). No additional maintainers or collaborators are appointed by this document. Maintainer appointments and elevated permissions require explicit owner approval.

## Decision process

Discuss requirements in issues/discussions when available; record accepted architecture in ADRs; use scoped branches and reviewable PRs; include actual test evidence and relevant domain sign-off. Maintainers decide whether to accept, decline or defer changes and maintain transparent reasoning. The roadmap sets priorities; scope changes need approval. Contributors can work via personal forks without direct write access.

## Official branch and release policy

Use the official main branch as the accepted baseline. Require review through pull requests for routine changes; prevent direct unreviewed contributor pushes, force pushes and deletion. Require at least one authorized non-author review once settings and reviewer capacity support it. Establish CI check requirements after CI is verified. Enable administrator exception only if needed for initial single-maintainer operations; document any emergency exception, its rationale and follow-up review. Do not represent policies as enforced until GitHub settings have been verified. See [branch protection policy](docs/BRANCH_PROTECTION.md).

Release approvals require applicable tests, data reconciliation, security review, regulated-domain validation and documented GO/NO-GO. Planning contributions do not imply production readiness.

The existing LICENSE remains unchanged; no rights in unrelated private or proprietary projects are implied. Formal contribution/legal and trademark policy requires owner review. Community members must follow the [code of conduct](CODE_OF_CONDUCT.md).
