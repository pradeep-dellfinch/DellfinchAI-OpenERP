# AI prompts for phased development

## Prompt 02 — UI/UX (Google Stitch)

Design an original responsive enterprise interface for an approved Dellfinch AI Open ERP module. Read approved requirements, user roles, workflows and acceptance criteria. Create accessible screens with keyboard-friendly operations, form validation, error/empty/loading states, appropriate localization, and relevant document/print layouts. Use synthetic data. Provide screen list, navigational map and state descriptions. Do not claim functional backend behavior.

## Prompt 03 — prototype (Google AI Studio)

Build a frontend prototype of the approved screens for the selected module. Reuse approved UI decisions, TypeScript interfaces and realistic synthetic fixtures. Label simulated workflows, avoid production credentials, and do not imply clinical or statutory compliance. Provide a demo and list unresolved requirements.

## Prompt 04 — Codex implementation

Read AGENTS.md, approved issue, architecture decision records, current branch and tests. Report baseline and planned changes. Implement only the accepted milestone; use migrations, authorization, input validation, transactional posting, duplicate prevention, audit, period locks and appropriate tests. Never touch customer production data. Keep existing changes intact. Run focused and regression tests; report commands, results, failures, reconciliation and changed files. Prepare reviewable commits/PR; stop for acceptance before next milestone.

## Targeted module prompts

- Foundation: approved stack, identity, scope isolation, CI and clean migrations.
- Masters/currency: company, branch, warehouse, currencies, date-effective rates, accounts and master validation.
- Sales/POS: pricing/tax/FX snapshots, invoice/returns, integrated stock and ledger, receipt allocation, concurrent numbering and printing.
- Purchase/inventory: PO/GRN/invoice workflow without double recognition, receipts/returns/transfers, batch/expiry and valuation.
- GST/localization: produce current verified rule matrix before implementation; do not submit live filings; reconcile against posted data.
- Healthcare/pharma: choose one approved workflow, require reviewed clinical/regulated requirements, protect data, audit access, validate the domain and shared ERP integration.
- Reports: use posted authoritative data; independent control queries, permission, drill-down and exports.
- Deployment: reproducible environments, migrations, backups/restoration, security review and smoke tests; no live installation without authorization.

## Independent review prompt (Claude or other reviewer)

Review actual source and test evidence against approved requirements. Do not modify source. Assess architecture, isolation, authorization, accounting, stock, FX, tax, clinical/pharma domain risks, concurrent numbering, rollback, audit, recovery, dependencies, performance and tests. Classify findings by severity with evidence, location, impact and proposed fix. State GO/NO-GO, remaining limitations and verification gaps. No approval based only on implementation claims.
