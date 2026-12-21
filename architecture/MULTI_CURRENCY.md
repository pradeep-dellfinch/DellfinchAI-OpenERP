# Multi-currency and financial architecture

Multi-currency is a core requirement from day one, not an add-on.

## Requirements

- Currency master: ISO 4217 identifiers, display symbol, decimal precision and rounding policy.
- Company-level base currency, transaction currency and optional group reporting currency.
- Customer/supplier preferred currency; foreign currency cash and bank accounts.
- Historical date-effective exchange rates, source, quote convention, approval and optional provider adapter.
- Invoice, receipt, purchase, return, journal and settlement records retain transaction currency, source amount, approved rate and base amount.
- Partial and cross-currency payments; allocation and remaining original/base balances; authorized realized FX difference.
- Period-end revaluation of eligible balances and reversal/adjustment policy; unrealized FX difference.
- Reports in base currency; optional original amounts and consolidated reporting after design review.

## Illustrative example (not a statutory accounting policy)

An INR-base company issues USD 100 at INR 80/USD, representing INR 8,000. It later receives USD 100 at INR 82/USD, representing INR 8,200 before fees. Reconcile the INR 200 difference through the reviewed FX posting policy, not by silently modifying the historical invoice. Partial payment, returns, revaluation and bank fees need their own test cases.

## Controls

Use decimal arithmetic, explicit conversion direction and deterministic rounding; persist posted rates; prohibit zero/negative incompatible rates; use atomic allocations, period locks, audit and duplicate prevention. Base-currency changes after posting require an approved migration policy, not casual settings edits.

## Acceptance scenarios

Equal-rate settlement, gain/loss, partial payment, multiple invoices, cross-currency payments, rate corrections before posting, historical stability, revaluation, reversals, zero-decimal and higher-precision currencies, rounding and reports. Finance specialists must validate posting and jurisdiction-specific policy before release.
