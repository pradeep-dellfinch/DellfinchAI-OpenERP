# Testing and acceptance

Plan unit, integration, API, browser E2E, permission and cross-tenant tests, migration verification, reconciliation, concurrency and recovery testing. Each requirement maps to test cases and evidence.

| Domain | Gate |
| --- | --- |
| Finance | Debits equal credits; trial balance, receivables and payables reconcile |
| Inventory | Quantities and values reconcile against stock movements, cost and reversals |
| Currency | Historical rates/amounts unchanged; settlements and revaluations reconcile |
| Tax | Tested configurations and reconciled documents/reports, current expert validation |
| Commercial | Atomic posting, duplicate prevention, numbering, returns, split payments |
| Clinical and pharma | Specialist-approved workflows, access control, record integrity/traceability |
| Security | No unresolved critical/high-risk findings; verified isolation |
| Operations | Backup/restoration, migrations, agreed performance metrics, deployment rehearsal |
| UAT | Representative business and clinical specialists approve relevant workflows |

Each milestone report includes baseline/commit, environment, commands, actual results, failures, limitations, reconciliation and GO/NO-GO. No test results are claimed at planning stage.
