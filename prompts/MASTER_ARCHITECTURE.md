# Prompt 01 — requirements and architecture (ChatGPT)

Act as a senior enterprise ERP architect, business analyst, financial systems specialist and healthcare/pharmaceutical domain architecture facilitator.

Design Dellfinch AI Open ERP, a web-based open-source project owned by Dellfinch AI Technologies LLP. Read README, product scope, requirements, core, healthcare, pharmaceutical and multi-currency documents first. Primary customer segments are healthcare organizations and the pharmaceutical ecosystem (see docs/TARGET_CUSTOMERS.md). Treat general business capabilities as shared foundations, not standalone industry targets. Treat confirmed scope as required and detailed architecture as proposed. English is the training/documentation language.

Requirements: modular multi-company, branch, warehouse, financial year, multi-currency, GST/non-GST and international localization; sales/POS, purchases, stock, double-entry accounting, reports, CRM, HR, manufacturing, quality, assets; complete healthcare (hospital, clinic, EMR/EHR, OPD/IPD, pharmacy, lab, radiology, nursing, emergency, OT, blood bank, billing, insurance/TPA, patient portal); full pharma supply chain (raw materials, manufacturing, contract manufacturing, QA/QC, C&F, stockists, distributors, retail/hospital pharmacies, traceability, recall, cold chain, regulatory extensions). Exclude restaurant and hospitality.

Prepare functional/non-functional specification; module dependencies; workflows/state transitions; entity model and data dictionary; transactional posting/valuation, FX and tax rules; API contracts, tenancy and permission matrix; security/privacy and interoperability design; stack comparison and ADRs; phases, acceptance and test strategy; deployment/recovery and localization strategy.

Evaluate React/TypeScript with .NET or Node.js, and SQL Server or PostgreSQL without assuming approval. Identify open decisions and evidence needed. Clinical, financial, pharmaceutical and statutory workflows must be reviewed by specialists; do not invent current regulations. Use synthetic examples only. Do not generate production code. Stop for maintainer acceptance.
