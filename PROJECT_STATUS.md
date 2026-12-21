# Project status — Dellfinch AI Open ERP

**Last updated:** 21 December 2026  
**Project owner:** Dellfinch AI Technologies LLP  
**Current phase:** Planning, requirements and system architecture  
**Production development:** Not started  
**Next acceptance gate:** ARCH-01 — approved architecture, technology stack and data design

This is a living status document. It reports verified project activity, not claims of completed ERP features or production readiness.

## Tracking links

- [Public GitHub Project board — Development Roadmap](https://github.com/users/pradeep-dellfinch/projects/1/views/1)
- [Development roadmap](ROADMAP.md)
- [Repository issues](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/issues)
- [Pull requests](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/pulls)
- [Community Discussions](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/discussions)
- [Training programme](training/README.md)
- [Contribution guide](CONTRIBUTING.md)

## Current status

| Workstream | Status | Evidence / next step |
| --- | --- | --- |
| Public repository and license | Completed | Repository created under `pradeep-dellfinch`; existing GPL-3.0 license retained |
| Product name, vision and revised scope | Documented | [Product scope](docs/PRODUCT_SCOPE.md); web ERP, GST/non-GST, multi-currency, complete healthcare and pharma ecosystem |
| Initial ERP module specifications | Documented | [Core ERP](modules/CORE_ERP.md), [Healthcare](modules/HEALTHCARE.md), [Pharmaceuticals](modules/PHARMACEUTICAL.md); detailed requirements still to be reviewed |
| Roadmap and AI development prompts | Documented | [Roadmap](ROADMAP.md) and [prompts](prompts/README.md) |
| English training baseline | Documented | [Training](training/README.md); future session links and numbering to be verified |
| Contributor governance and onboarding | Completed | [Onboarding](docs/CONTRIBUTOR_ONBOARDING.md), [governance](GOVERNANCE.md), [maintainers](MAINTAINERS.md), code of conduct and issue/PR templates |
| Repository collaboration controls | Completed | `main` branch protection and Discussions enabled; [protection policy](docs/BRANCH_PROTECTION.md); administrator exception temporarily retained |
| Beginner-friendly contribution | Open | [Issue #1](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/issues/1) — review English contributor documentation |
| GitHub Project board | Completed | Public and linked to the repository, with seven workflow columns, initial tracking cards and dated status update |
| Detailed requirements refinement | Requirements Review | Review scope, clinical/regulated work and accounting acceptance criteria |
| Technology stack and architecture | Requirements Review | Compare candidates, approve ADRs, tenancy, currency, tax and database designs |
| UI/UX and detailed workflows | Not started | Start approved designs after relevant requirements are accepted |
| Production application development | Not started | CORE-01 follows ARCH-01 acceptance; no production code in the repository |
| Automated software testing, release and deployment | Not started | Establish CI and tests as implementation begins; no production release |

Restaurant and hospitality remain excluded from the current product scope.

## Board workflow

Backlog → Requirements Review → Ready for Development → In Progress → Testing → Code Review → Accepted / Completed.

A completed planning or repository-setup card is not a completed ERP feature. Move work to Ready for Development only after scope, dependencies and acceptance criteria have been approved. Requirements Review means awaiting/refining decisions, not that production implementation is authorized. Draft roadmap cards are planning items, not independently approved repository issues.

### Initial board snapshot

| Column | Items at setup |
| --- | --- |
| Backlog | Issue #1; CORE-01 production foundation; future HC/PH development |
| Requirements Review | ARCH-01 architecture and stack; REQ-02 detailed specifications |
| Ready for Development / In Progress / Testing / Code Review | No production tasks at board initialization |
| Accepted / Completed | Initial planning documents published; contributor governance and repository protections verified |

The live board will change as new issues, PRs and decisions are recorded.

## Next actions

1. Review the planning baseline and clarify unresolved scope.
2. Compare candidate frontend/backend/database technologies and approve the architecture decision records (ADRs).
3. Design company/tenant isolation, data and transactional posting architecture, inventory, multi-currency and international tax controls.
4. Refine core ERP, healthcare and pharmaceutical business workflows with applicable specialists and acceptance tests.
5. Obtain explicit ARCH-01 acceptance before production coding.
6. Add verified training video links and session summaries as available.

No release dates, production functionality, clinical or regulatory validation are claimed. The existing branch rule and contribution permissions remain unchanged; automated CI and mandatory code-owner review are deferred until the required infrastructure and reviewers are available.

## Status update routine

After each training session or significant development milestone:

- Record the verified session summary, prompts, decisions, evidence and unresolved questions in `training/`.
- Update this document and the relevant issues / project board cards; use status based on actual evidence.
- Update `ROADMAP.md` for approved priority/scope changes and ADRs for approved technical decisions.
- Update `CHANGELOG.md` for accepted changes, and attach actual test/reconciliation evidence where applicable.
- Add verified video links and next-session objectives. Use English going forward.
- Publish a dated GitHub Project status update, and open a reviewable pull request for repository documentation. Do not bypass the protected main branch.

Maintainers coordinate the updates. Never include private customer or patient records, credentials, production backups or proprietary source in public artifacts. Do not invent progress, results or deadlines.

## Status history

| Date | Update |
| --- | --- |
| 21 Dec 2026 | Initial project planning and English training documentation published ([commit](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/commit/4ebb47a8b8fdf0fba2b8f1fc82239fcb31e6a38d)) |
| 21 Dec 2026 | Contributor governance, code ownership and onboarding published ([commit](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP/commit/d2b0fa62baca1f43041efbdbe01f136e691a04d9)); issue #1 created; main protection and Discussions verified |
| 21 Dec 2026 | Public development roadmap board established and first project status update published; this status baseline submitted for review |
