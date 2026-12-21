# Logical data architecture — proposal

Identify domain entities first. Physical schema, identity types, tenancy strategy and migrations depend on the approved stack and domain review.

| Area | Candidate entities |
| --- | --- |
| Foundation | Company, Branch, Warehouse, FinancialPeriod, User, Role, Permission, DocumentSequence, AuditEvent |
| Masters | Party, PartyAddress, Item, ItemCategory, Unit, UnitConversion, Barcode, PriceList, TaxProfile |
| Commercial | Quotation, SalesOrder, Delivery, SalesInvoice, SalesInvoiceLine, Return, PurchaseOrder, GoodsReceipt, PurchaseInvoice |
| Finance | Account, Journal, JournalLine, Payment, Allocation, OpenItem, BankAccount, Currency, ExchangeRate, Revaluation |
| Inventory | ItemBatch, SerialNumber, StockMovement, StockBalanceProjection, Transfer, Adjustment, StockCount, CostLayer |
| Clinical | Patient, Encounter, Appointment, Admission, Bed, ClinicalNoteVersion, ClinicalOrder, Prescription, Specimen, ResultVersion, Consent, ChargeReference |
| Pharmaceutical | FormulationVersion, ManufacturingOrder, ProductionBatch, MaterialConsumption, QualitySample, QualityResult, BatchDisposition, Recall, TraceEvent, Deviation, CAPA |

## Data constraints

- Explicit company ownership and scoped relationships for tenant-owned records.
- Unique document sequence by policy and period; transaction-safe generation.
- Decimal types for money, exchange rates and quantities; precision chosen with test scenarios.
- Source and base amounts, currency, rate and tax snapshots on posted documents.
- Immutable posted journal/stock movements with authorized linked reversal; drafts editable under policy.
- Historical versions of clinical and regulated records; documented access controls and retention.
- No direct patient details in shared financial reporting beyond operationally necessary authorized references.
- Report projections are rebuildable or reconcile to source ledgers.

## Required design artifacts

ER diagram and cardinalities; field dictionary; indexes and constraints; state transitions; tenant-boundary threat model; migration and rollback strategy; independent reconciliation queries; synthetic fixtures. All pending detailed design approval.
