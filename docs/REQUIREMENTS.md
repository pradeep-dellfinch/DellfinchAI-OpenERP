# Requirements baseline

Primary target industries: healthcare and pharmaceuticals. Shared ERP requirements support those industries; they are not separate general-industry commitments. See [Target customers](TARGET_CUSTOMERS.md) and the draft [Requirement gathering and analysis](REQUIREMENT_GATHERING.md) for scope, stakeholder questions and proposed acceptance scenarios. Existing F-series identifiers remain the authoritative high-level baseline pending formal SRS refinement.

## Functional requirements

| ID | Requirement | Acceptance intent |
| --- | --- | --- |
| F-01 | Company, branch, warehouse, year and scoped roles | No unauthorized cross-company or branch access |
| F-02 | Product/party/account/tax masters and document numbering | Valid references and concurrent numbering uniqueness |
| F-03 | Sales, purchase and POS workflows | Drafts do not post; confirmed transactions reconcile |
| F-04 | Stock ledger and valuation | Quantity/value reconcile; batch/serial traceability; policy-driven negative stock |
| F-05 | Integrated accounting | Debits = credits; receivables/payables reconcile with settlements |
| F-06 | Multi-currency | Preserve source/base amounts, rates and rounding; FX differences reconcile |
| F-07 | GST and non-GST billing; extensible localization | Correct configuration and review against applicable current rules |
| F-08 | Reporting, filters, drill-down and exports | Reports reconcile with authoritative posted data |
| F-09 | Healthcare ecosystem | Clinical and financial references controlled; tested authorization and workflow review |
| F-10 | Pharmaceutical ecosystem | Batch-level traceability, approved disposition controls and reviewed regulated workflows |
| F-11 | Manufacturing, CRM, HR, assets and BI | Module-specific specifications accepted before implementation |
| F-12 | A4 and thermal output | Verified documents and representative physical printer tests |
| F-13 | Administration/audit/period locking | Authorized actions recorded and locked data protected |
| F-14 | English training and modular localization | English materials; translatable UI labels, currencies, dates and formats |

## Non-functional requirements

- Security: least privilege, server-side authorization, secure sessions, secret management, tenant scope on each protected request.
- Reliability: atomic posting, idempotency, optimistic/concurrency controls, reversals rather than destructive edits to posted transactions.
- Data protection: synthetic public fixtures only; audit access to sensitive clinical information; validate retention, consent and deletion policies by jurisdiction.
- Maintainability: modular boundaries, documented API contracts, schema migrations, ADRs, code review, automated tests.
- Accessibility: keyboard-friendly POS, readable form errors, responsive layouts and accessibility verification.
- Recovery: backups, measured recovery objectives and tested restoration; agree RPO/RTO before release.
- Performance: agree representative users, transaction volumes and response time targets; benchmark rather than assume.
- Observability: health checks, metrics and sanitized logs without sensitive payloads.
- Deployment: repeatable installation, environment separation and migration rehearsal.

## Acceptance

Requirements must be refined into module-level user stories and traceable test cases. No financial, clinical, statutory or manufacturing compliance claims before applicable professional validation and documented acceptance.
