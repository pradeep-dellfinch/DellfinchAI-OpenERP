# Technology stack — decision required

The platform is confirmed as web-based. The technology choices below are proposed for architecture review, not approved.

| Layer | Candidate A | Candidate B |
| --- | --- | --- |
| Frontend | React + TypeScript | React + TypeScript |
| Styling | Tailwind CSS | Tailwind CSS |
| API | ASP.NET Core with C# | Node.js + TypeScript |
| Database | SQL Server or PostgreSQL | PostgreSQL |
| Data access | Entity Framework Core | ORM/query tooling selected with review |
| Tests | xUnit, Vitest, Playwright | Unit/integration test runner, Vitest, Playwright |
| Documentation | OpenAPI, Markdown | OpenAPI, Markdown |
| Deployment | Container or supported IIS/Linux profile | Container or supported Linux profile |

Evaluate supported long-term versions, team familiarity, cost of deployment, database licensing, migration discipline, open-source dependency compatibility, contributor onboarding, transaction integrity, hosting portability and security maintenance. PostgreSQL is an open-source candidate worth evaluating; no final database or backend has been chosen.

## Decision procedure

1. Compare alternatives using a small proof of concept with synthetic data.
2. Test company isolation, transactional stock/ledger posting, decimal currency rounding and concurrent numbering.
3. Document version pinning and dependency/license review.
4. Approve ADR and bootstrap only after decision.

Do not start production source code until the architecture baseline and stack are approved.
