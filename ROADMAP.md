# Development roadmap

Healthcare and pharmaceuticals are the primary customer industries; CORE phases deliver the shared ERP foundation for those domains. All phases are planned until evidence and maintainer approval establish completion. No release dates are committed.

| Phase | Deliverable | Acceptance gate |
| --- | --- | --- |
| PLAN-01 | Product scope, requirements, training, governance | Owner reviews this baseline |
| ARCH-01 | Architecture, ADRs, stack, tenant/data/currency/tax design | Architecture and security review |
| CORE-01 | Web foundation, identity, permissions, CI and company context | Isolation, clean build and migrations |
| CORE-02 | Masters, branches, warehouses, currency, periods | Master integrity and multi-currency tests |
| CORE-03 | Accounting/stock posting foundation | Atomic posting, balanced ledger and independent reconciliation |
| CORE-04 | Sales/POS, purchase, payments, inventory and tax | Integrated transaction, print, reporting and tax review |
| CORE-05 | Reports, CRM, HR, manufacturing, assets and BI | Scope-specific acceptance tests |
| PH-01 | Retail pharmacy and pharmaceutical distribution | Units, batch/expiry, returns, schemes and reconciliation |
| HC-01 | Patients, appointment, OPD, EMR and prescription | Clinical/privacy review |
| HC-02 | Laboratory, radiology and hospital pharmacy | Order/result and fulfillment validation |
| HC-03 | IPD, nursing, emergency, OT, blood bank | Specialist workflow validation |
| HC-04 | Hospital billing, insurance and portals | Charge/settlement reconciliation and privacy review |
| PH-02 | Pharmaceutical and contract manufacturing | Batch genealogy, costing and validation |
| PH-03 | QA/QC, CAPA, stability, recall, cold chain, regulatory extensions | Specialist and traceability review |
| REL-01 | Deployment, restoration, performance, security and UAT | Independent GO/NO-GO before production |

Each milestone has a requirements baseline, issue(s), approved design, implementation branch, tests, reconciliation, review, release notes and explicit acceptance. Dependencies may require changes to this proposed sequencing. Restaurant and hospitality remain excluded.
