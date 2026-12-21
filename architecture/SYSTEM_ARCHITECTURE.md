# System architecture — proposed

Start with a modular monolith, not microservices. Maintain explicit domain boundaries; use transactional consistency for financial and stock postings and asynchronous integration only where appropriate.

```mermaid
flowchart TD
 A[Responsive browser UI] --> B[API and authentication]
 B --> C[Company and permissions context]
 C --> D[Core domain modules]
 C --> E[Healthcare modules]
 C --> F[Pharmaceutical modules]
 E --> D
 F --> D
 D --> G[Transactional data store]
 E --> G
 F --> G
 G --> H[Reporting, audit and reconciliation]
 D --> I[Integration adapters]
 E --> I
 F --> I
```

## Layers

- Web UI: role-specific workspaces, accessible forms, state and error handling.
- API: validated requests, versioned contracts, identity and authorization, no client-only security gates.
- Application/domain: explicit use cases, tax/currency rules, inventory and accounting posting, approval states and idempotency.
- Data: migrations, integrity constraints, row/company scope, transactions, reliable audit and backup.
- Integration: external exchange rates, statutory reporting, printers, interoperability and portals via replaceable adapters.

## Posting invariants

Drafts do not affect financial or inventory ledgers. Posting validates authorization, company/period context, numbering, currency, tax, quantities and balances; all required ledger movements commit together or roll back. Returns/reversals reference original transactions where applicable; historical document snapshots are not silently rewritten. Every affected report is independently reconciled.

## Pending decisions

Final stack, database, tenancy model, clinical record separation model, integration deployment, event/outbox design, audit retention, performance targets and deployment profiles. Record decisions as ADRs before implementation.
