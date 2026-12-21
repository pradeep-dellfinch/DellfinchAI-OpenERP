# Requirement gathering and analysis

**Project:** Dellfinch AI Open ERP  
**Owner:** Dellfinch AI Technologies LLP  
**Baseline date:** 21 December 2026  
**Version:** 0.1 — discovery draft for stakeholder and maintainer review

This document captures the requirements discovery stage, not a signed-off SRS. It consolidates project discussions and proposed acceptance scenarios. Stakeholder interviews, approved module specifications, technology decisions and regulatory validation remain outstanding. The confirmed product focus is healthcare and the complete pharmaceutical ecosystem. See [Target customers](TARGET_CUSTOMERS.md) for customer segments and the [requirements baseline](REQUIREMENTS.md) for existing F-series identifiers.

## 1. Business objectives and scope

- Develop an internationally adaptable, open-source, browser-based ERP with English project documentation and training.
- Serve hospitals, clinics, diagnostic centres, laboratories, pharmaceutical manufacturers, distributors, pharmacies and related healthcare organizations.
- Integrate sales, purchasing, inventory, finance, payments, manufacturing, quality, CRM, HR, assets and reporting through common enterprise services for these industries.
- Support multiple companies, branches, warehouses, financial years, currencies, GST and non-GST configurations, and modular country-specific localization.
- Enable authorized use on desktop, tablet and mobile browsers, with repeatable cloud and on-premises installation options.
- Enable collaborative requirements, architecture, development, testing and acceptance using GitHub and AI-assisted development.
- Prioritize financial accuracy, traceability, patient privacy, security and documented professional validation.
- Exclude restaurant and hospitality, and do not treat standalone general retail, FMCG/wholesale, manufacturing or service industries as current product targets. Shared business workflows remain necessary for the target industries.

## 2. Stakeholders and discovery methods

| Stakeholder | Discovery topics |
| --- | --- |
| Business owners and executives | Revenue, cost, profitability, cash flow, branch performance, consolidation |
| Accountants, finance and auditors | Controls, tax, financial statements, stock valuation, settlements, period locks, reversals, reconciliations |
| Sales, billing and cashier teams | POS, pricing, discounts, barcodes, payments, refunds, printing, till reconciliation |
| Procurement and warehouse staff | Supplier approval, order/receipt matching, stock quantities, batch/expiry, dispatch and transfer |
| Manufacturing and quality teams | Formulas, material consumption, production batches, genealogy, costing, QC, QA, approval and recalls |
| Doctors and clinical administrators | Patient identity, appointments, encounters, documentation, orders, prescriptions and workflow validation |
| Nursing and ward personnel | Assigned care, observations, ward stock, medication administration records and discharge operations |
| Laboratory and radiology teams | Orders, samples, analyzers/imaging, verification, report amendments and controlled access |
| Pharmacists and pharmaceutical distributors | Batch and expiry, packing and units, prescription links, dispensing, trade schemes, returns and credit |
| Hospital billing, insurance and TPA teams | Charges, deposits, packages, insurer eligibility, claims, settlement and patient balances |
| Patients | Authorized appointments and access to their own records and invoices |
| IT, security and privacy personnel | Installation, identity, authorization, privacy, recovery, monitoring and interoperability |
| Project maintainers and contributors | Documentation, issue tracking, feature review, evidence, test data and release controls |

Use structured interviews, process observation, review of authorized non-confidential transaction documents, workshops, workflow maps, prototype walkthroughs, gap analysis, acceptance scenarios and current official regulatory research. Do not copy proprietary ERP code or publish real patient/customer records. Record each requirement with its source, owner, reason, priority, applicable jurisdiction, dependencies, workflow, acceptance test, review status and unresolved questions.

## 3. Common enterprise foundation

The following analysis elaborates the F-series high-level requirements without renumbering them. Detailed requirement IDs and priorities should be finalized in the SRS, then linked to issues and tests.

| Domain | Required capabilities and analysis |
| --- | --- |
| Administration and identity | Multi-company, branch, warehouse, department, cost centre, year, authorized users and roles; scoped API permissions, approval workflows, numbering, period locking, audit, module activation and company preferences |
| Masters | Products/services, categories, brands, units and conversions, variants, barcodes, parties, currency, tax, accounts, prices, locations, opening stock and balances; validated import and duplicate prevention |
| Sales and POS | Quotations, orders, reservation, delivery, invoices, cash/credit billing, barcode and fast search, discounts, trade schemes, payments/split/partial collections, advances, settlements, returns and credit notes, cashier shifts, A4 and thermal output; direct billing without mandatory preceding documents |
| Procurement | Requisition, RFQ and supplier selection, PO, goods receipt, inspection as applicable, purchase invoice, expense and landed cost, returns/debit notes, advances, supplier payments, ageing and approvals; prevent double stock recognition for linked receipts and invoices |
| Inventory | Authoritative movement ledger, warehouses/locations, batch/lot/serial, manufacture and expiry dates, reservation, quarantine, approved/restricted stock, transfers, returns, adjustments, counts, expiry/damage, labels, replenishment, ageing, valuation and configurable negative-stock controls; separate allocation policy (e.g., FEFO) from financial valuation |
| Financial accounting | Double-entry journals, vouchers, chart of accounts, customer and supplier subledgers, receipts/payment allocation, cash and bank, reconciliation, cost centres and budgets, assets, trial balance, P&L, balance sheet, cash-flow reporting, closing and intercompany/consolidation requirements |
| Multi-currency | Company base currency, source transaction currency, currency precision, historical exchange rates, foreign cash/bank, foreign invoices and settlements, realized and unrealized exchange differences, revaluation, rounding and group reporting currency where approved; never hardcode INR |
| Taxation and localization | GST registered/unregistered and applicable alternative configurations, tax-inclusive/exclusive amounts, item classification, effective-date profiles, appropriate billing documents, adjustments, tax ledger/reconciliation, validated return exports and optional e-invoice/e-way bill adapters; international tax, language, date and document extensions |
| Manufacturing | Versioned BOM/formula, planning and materials requirements, work orders, requisitions, consumption, WIP, yield, waste, output, subcontracting, costing and QC integration |
| CRM | Leads, quotations, opportunities, follow-ups, communications, territories, sales representatives, targets, complaints and service requests |
| HR and payroll | Employee records, departments, shifts, attendance, leave, salary structures, reimbursement, payroll posting and country-specific requirements |
| Assets and maintenance | Acquisition, depreciation, transfers/disposal, lifecycle, maintenance, calibration, warranty and equipment utilization |
| Reporting | Company/branch/warehouse/date filtering, permission-based access, drill-down, export, sales and purchase/collection registers, stock movement and valuation, expiry, ageing, reconciled financial and tax reports; dashboards and management analytics |

**Posting analysis:** Drafts do not affect authoritative ledgers. Approved postings integrate inventory and financial movements in a transaction, enforce period locks and authorization, prevent duplicate submissions and document numbering collisions, and use linked reversals/returns rather than silent edits to posted records. Reports reconcile independently against authoritative movements. Accounting methods and country-specific statutory rules remain subject to expert review.

**Currency example (synthetic):** a USD 1,000 invoice at INR 85 per USD has INR 85,000 base value. A settlement at INR 86 per USD has INR 86,000 base value, with an illustrative INR 1,000 exchange difference before other adjustments. Preserve both currencies and rates; validate the accounting treatment and policy. These are hypothetical rates.

## 4. Healthcare requirements and workflow analysis

| Area | Proposed discovery requirements |
| --- | --- |
| Patient records | Unique patient identity, demographic data, consent, duplicate checks, authorized care relationships, access auditing and linked records |
| Appointments and OPD | Doctor schedules, appointments, tokens/queues, rescheduling, encounters, clinical notes, diagnosis coding and clinician-authored orders |
| EMR/EHR | Longitudinal record, allergies, clinical documents, amendments, access and retention policies |
| Laboratory | Test catalogue, orders, specimen collection and association, tracking, processing, result entry, verification and authorized release; analyzer integration |
| Radiology | Imaging requests, scheduling, reports, image-system references and authorized access; evaluate DICOM/PACS |
| Pharmacy | Reviewed prescriptions, OPD/IPD dispensing, patient/ward requests, stock by batch, returns, discharge medication and billing |
| IPD | Admission, wards, rooms, beds, moves, occupancy, discharge and associated charges |
| Nursing | Assigned patient workflow, observations, notes, medication administration records and ward requests |
| Emergency and operation theatre | Emergency identity and clinician-led triage records; surgery scheduling, resources, consent and clinical documentation |
| Blood bank | Donor/component records, inventory, traceability and controlled specialist-approved workflows |
| Billing and insurance | Service and department charges, packages, advance deposits, invoices, payments, refunds, receivables, insurer/TPA preauthorization, claims and settlement |
| Patient portal | Authorized access to appointments, personal records, reports and invoices |
| Facility operations | Housekeeping related to clinical facility operations, equipment and calibration, staffing, dietary orders, rehabilitation and management dashboards |
| Interoperability | Evaluate HL7 FHIR profiles, DICOM/PACS, lab analyzers, coding standards, country-specific digital health and approved insurance interfaces; choose actual versions after review |

Typical operational path: patient registration > appointment or encounter > clinician-led consultation > authorized orders > laboratory/radiology/pharmacy fulfillment > admission if required > charges, billing, insurance and settlement > discharge or follow-up. Actual clinical pathways differ; this is not a mandatory treatment sequence.

Clinical information is separated from financial records through controlled references. System administrators must not automatically have clinical-record access. Patient/sample/order association, verification, amendments, permissions, consent, emergency access, audit and recovery require explicit approved safety scenarios. Clinical workflows must be reviewed by qualified healthcare professionals. AI must not independently diagnose, prescribe, or approve clinical results.

## 5. Pharmaceutical requirements and workflow analysis

| Area | Proposed discovery requirements |
| --- | --- |
| Product master | Brand/generic name, ingredients/composition, strength, dosage form, therapeutic classification, manufacturers/divisions, packaging, conversions, manufacturing/expiry dates, storage, MRP and trade prices, regulatory classification and product identifiers |
| Raw materials and suppliers | Supplier qualification, purchase, lot receipt, sampling, quarantine and approved material |
| Manufacturing and contract manufacturing | Versioned formulas, batch work orders, dispensing and consumption, process and packing records, yield/waste, WIP, material/labour/overheads, batch genealogy, contract material ownership and output reconciliation |
| Quality management | Raw/in-process/finished testing, certificates of analysis, QA reviews, approved/rejected/quarantined disposition, batch release, controlled SOPs, deviation and CAPA, change control, stability, calibration, complaints and supplier performance |
| Distribution | C&F agents, stockists, wholesale and distributor tiers, territory, price lists, sales reps, free quantity/schemes, secondary sales, routes, trade credit, claims, shortage/breakage/expiry returns, settlement and ordering portals |
| Retail pharmacy | Barcode and brand/generic/composition search, batch selection, expiry checks, strip/tablet/box conversion, MRP/pricing, prescription references, patient/doctor fields, configured regulatory registers, billing, credit, returns, replenishment and print formats |
| Hospital pharmacy | OPD and IPD dispensary, clinician-authorized prescription link, patient charges, ward stock and issues, returns, discharge medication, medication administration references |
| Traceability and recall | Raw material lot to finished batch to dispatch/receipt/sale/dispense, approved disposition controls, tracing affected stock and receiving locations, recall actions, complaints and reverse flows |
| Cold chain and serialization | Configurable storage requirements and temperature monitoring integrations, exception records, identifiers and reporting where applicable |
| Pharmacovigilance and regulatory extensions | Adverse event recording and review, jurisdiction-specific record and reporting requirements; no claims of certification or compliance |

Typical material path: raw material procurement > receipt and quarantine > quality approval > batch production > quality testing and approved release > dispatch to distributor/stockist > pharmacy or hospital receipt > sale/dispense, with authorized reverse flows for returns, expiry and recall. Both backward and forward batch genealogy must be testable. No unapproved batch may be released or dispatched through an ordinary stock action. Generic medicine searches may assist authorized pharmacists but must not automatically substitute medications.

Use current applicable official sources and qualified pharmaceutical/regulatory experts to determine detailed manufacturing, quality, record integrity, cold chain and traceability requirements. WHO GMP guidance is an initial research reference, not evidence of compliance: https://www.who.int/teams/health-product-policy-and-standards/standards-and-specifications/norms-and-standards/gmp. HL7 FHIR is an initial interoperability research reference: https://www.hl7.org/fhir/. Neither reference establishes a selected standard version or release approval.

## 6. AI and automation

Proposed capabilities include business analytics, demand forecasting, replenishment suggestions, anomaly detection, document extraction, customer support, workflow assistance and clinician-reviewed documentation assistance. Preserve human review of consequential financial, regulatory and clinical decisions, log authorized activities, protect confidential and patient data, validate output, and keep core transactions usable when AI services are unavailable.

## 7. Non-functional and deployment requirements

- Security and privacy: least privilege, server-side scope and access checks, secure authentication and sessions, secrets management, audit of sensitive record access, jurisdiction-specific consent and retention.
- Transaction integrity: atomicity, idempotency, concurrency-safe sequences, validated states, restricted posted changes and independent reconciliation.
- Performance: agree expected companies/sites, simultaneous users, billing counters, item volume, transactions/day and response-time targets before benchmarking.
- Availability/recovery: agree RPO/RTO and uptime; test backup, restore and downtime procedures using synthetic data.
- User experience: keyboard-friendly POS, responsive browser forms, clear validation, accessible interfaces and localization.
- Maintainability/extensibility: modular boundaries, documented interfaces, versioned schemas, migrations, code review, automated tests and integration adapter contracts.
- Monitoring: service health and sanitized audit/log/metric outputs without confidential payloads.
- Deployment: separated development/test/staging/production; repeatable local-server and cloud profiles. Local-network web access is distinct from client-disconnected/offline synchronization; disconnected transactions need separate requirements and conflict analysis.
- Collaboration: English training and documentation, issues, reviewable branches and PRs, CI where verified, decision records, version and release management, security reporting and synthetic public fixtures.

## 8. Stakeholder questions

| Area | Questions to resolve |
| --- | --- |
| Organization and deployment | How many entities, branches, warehouses, users and counters? Local network or cloud? What recovery, uptime, connectivity and integration constraints apply? |
| Finance and tax | Which financial standards, valuation policies, chart of accounts, currency/rate sources, settlement rules, tax jurisdictions, reporting documents and approval controls? |
| Sales and purchasing | Which pricing methods, schemes, credit limits, receipt-to-invoice requirements, return rules, print formats and delivery workflows? |
| Inventory | Which units, batch and lot policies, expiry, serials, warehouse locations, allocation, negative-stock and quarantine rules? |
| Healthcare | Which facilities, specialties, roles and workflows? How is identity verified? Which results and prescriptions require review? What consent/record policies apply? Which devices, imaging, labs and insurer integrations? |
| Hospital billing | What tariffs, packages, advances, insurer/TPA approvals, invoice timing, discharge processes, adjustments, patient collections and reconciliation? |
| Pharma manufacturing and quality | Which product classes, approved formulations and processes, release controls, electronic records, quality validations, raw/finished materials, contract arrangements and applicable regulators? |
| Pharma distribution and pharmacy | How are units, MRP and price lists managed? Which schemes, return/expiry claims, batch recall, serialization, cold chain, dispensing and regulated registers are needed? |
| Community | Who reviews clinical, financial and regulated workflow changes? What contribution capacity, training examples and release acceptance evidence are available? |

Gather evidence with representative users and domain professionals; disagreements should be resolved by documented owner decisions. Requirements remain provisional until reviewed.

## 9. Proposed acceptance scenarios

| Scenario | Expected result |
| --- | --- |
| Posted sale, purchase or return | Required stock and journal entries commit together or roll back; no duplicates |
| Credit invoice and partial settlement | Subledger balances and open invoices reconcile with authorized payments |
| Linked goods receipt and invoice | No duplicate stock recognition |
| Multi-currency settlement | Source currency, historical rate, base values and approved exchange difference reconcile |
| Warehouse transfer | Source and destination stock reconcile with authorized movement |
| Closed period | Posting rejected according to lock policy |
| Company/branch authorization | Unauthorized protected API request rejected |
| Clinical record access | Only authorized care-related access; audit and amendment records retained |
| Laboratory result | Correct patient/specimen/order association; authorized verification and release |
| Pharmacy dispensing | Correct patient/order where applicable, allowed batch, unit and quantity; stock/charges consistent |
| Pharmaceutical batch release | Unapproved batch not available for ordinary dispatch |
| Product recall | Affected lot/batch movement and recorded receiving locations retrievable; action history recorded |
| Backup restore | Restored synthetic data opens and reconciles with baseline |

Detailed clinical, pharmaceutical, tax and other regulated acceptance tests require specialist-approved expected results. No tests have been executed for this planning document.

## 10. Prioritization and dependencies

Use Must/Should/Could/Won't for each release and maintain stable IDs in the formal SRS. Foundation and accounting/stock/currency/tax engines enable common transactional workflows; clinical identity, privacy and pharmaceutical quality/disposition controls need early design. See [Roadmap](../ROADMAP.md) for the proposed sequence. Healthcare and end-to-end pharmaceuticals remain the primary long-term scope; exact release sequencing is not yet accepted. Restaurant/hospitality and standalone general-industry solutions are outside the current industry focus.

## 11. Open decisions and risks

| Open decision or risk | Required action |
| --- | --- |
| First operational release and clinical/pharma sequence | Obtain maintainer approval of priorities and dependency analysis |
| Technology stack, database and tenancy | Compare candidates and document ADRs before production implementation |
| Accounting, valuation, tax and FX rules | Approve independently reviewed policy and reconciliation scenarios |
| Healthcare safety, privacy and interoperability | Validate by qualified clinical, technical and privacy experts |
| Pharmaceutical regulatory and quality workflows | Confirm jurisdictions/product classes and approve validation strategy |
| Country and adjacent industry coverage | Confirm intended markets and medical-device/other adjacent segments before expansion |
| Performance/availability and offline synchronization | Establish measurable requirements and representative benchmarks |
| Contribution and licence governance | Follow existing repository policy and existing LICENSE; separate any legal/trademark decisions for owner review |
| Scope and AI-generated errors | Review priorities, track requirements, use automated tests, verify facts and independently review outputs |

## 12. Next deliverables

1. Review target customers, stakeholder questions and proposed scope with the owner.
2. Conduct actual interviews and specialist reviews; document decisions and evidence without publishing private records.
3. Prepare the formal SRS, unique detailed identifiers and traceability matrix linked to existing F-series requirements.
4. Approve initial release scope and architecture/technology decisions.
5. Proceed with reviewed module milestones, tests and explicit acceptance; no production development or compliance claims are established by this document.

Status: requirements discovery baseline prepared; stakeholder validation and SRS remain pending.
