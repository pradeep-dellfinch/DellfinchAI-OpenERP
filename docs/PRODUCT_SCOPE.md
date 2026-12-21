# Product scope

Baseline: 21 December 2026. User-confirmed requirements include a web ERP, GST and non-GST configurations, multi-currency, complete healthcare, entire pharmaceutical ecosystem, and healthcare and pharmaceuticals as the primary target industries, and exclusion of restaurant/hospitality for the present phase. Detailed requirements are planned, not implemented.

## Target customers

See [Target customers](TARGET_CUSTOMERS.md) for the healthcare and pharmaceutical segments. Shared ERP services described below support these industries; they do not imply separate general-industry product commitments.

## Common ERP

| Domain | Planned capabilities |
| --- | --- |
| Administration | Companies, branches, warehouses, financial years, users, roles, permissions, audit, approvals, document numbering, period locks |
| Masters | Items, SKUs, parties, units, conversions, prices, barcode, categories, brands, tax profiles, accounts |
| Sales | Quotation, order, delivery, invoice, POS, return, credit note, collections, receivables, A4 and thermal print |
| Purchase | Requisition, order, goods receipt, invoice, returns, debit notes, supplier payments, landed cost |
| Inventory | Stock movement ledger, opening stock, batches/expiry, serial numbers, transfers, adjustments, counts, valuation, replenishment |
| Accounting | Double-entry chart of accounts, vouchers, ledgers, bank reconciliation, trial balance, P&L, balance sheet, ageing, closing |
| Multi-currency | Company base and transaction currencies, historical exchange rates, settlements, FX gains/losses, revaluation; consolidated currency as proposed extension |
| Tax | GST registered/unregistered, configurable domestic and international tax profiles, reporting and integration adapters |
| CRM | Leads, opportunities, customer interactions, territories and follow-ups |
| HR and payroll | Employee master, attendance, leave, payroll, localization |
| Manufacturing | BOM, production planning, work orders, material consumption, WIP, yield, costing and quality |
| Assets | Fixed assets, depreciation, maintenance and calibration |
| BI and AI | Dashboards, drill-down, analysis, forecasting and reviewed workflow assistance |

## Healthcare

Patient registration, appointment and queue management, OPD, IPD, EHR/EMR, prescription and nursing, laboratory, radiology, pharmacy, operation theatre, emergency, blood bank, integrated hospital billing, insurance/TPA, patient portal, equipment and operational dashboards. Clinical workflows and interoperability must be validated separately. See [Healthcare](../modules/HEALTHCARE.md).

## Pharmaceutical ecosystem

Raw-material suppliers; pharmaceutical and contract manufacturers; formulation/BOM, batch production, costing, quality; C&F agents, super stockists, wholesalers/distributors; retail and hospital pharmacies; medical representatives; portals, cold chain, serialization, recall, traceability and pharmacovigilance. See [Pharmaceutical](../modules/PHARMACEUTICAL.md).

## International and platform capabilities

Multi-company, branch, warehouse, financial year, currency. Configurable localization, documents, tax, and languages. English default; multilingual UI proposed. Browser access from desktop, tablet and mobile; local-server and cloud deployment profiles proposed. Consolidated reporting, AI integration and country-specific integrations require feasibility and requirements approval.

## Current exclusions

Restaurant and hospitality industry modules. Standalone general retail, FMCG/wholesale, manufacturing and service-industry solutions are not current target industries; the underlying shared business capabilities remain in scope for healthcare and pharma. New scope changes require a documented decision. Do not infer a commitment to support every possible regulatory jurisdiction or workflow from this vision.
