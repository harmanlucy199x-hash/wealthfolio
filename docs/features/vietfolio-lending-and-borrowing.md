# Vietfolio Lending & Borrowing

## Purpose

Add a first-class, local-first module for private loans and debts. This module complements (rather than duplicates) portfolio holdings, spending, and any existing net-worth liability summaries.

The module has two directions:

- **Money lent (receivables):** another person or organization owes the user principal and, where applicable, interest.
- **Money borrowed (payables):** the user owes a lender principal and, where applicable, interest.

It is not a bank connection, payment processor, credit bureau, or legal contract generator. Users record agreements and actual cash movements manually.

## Product requirements

### Loan register

- Separate tabs for **Cho vay** and **Đi vay**, with a combined overview.
- Summary cards: original principal, outstanding principal, accrued/unpaid interest, principal recovered/repaid, due soon, and overdue.
- Search and filters by counterparty, status, currency, start date, and maturity date.
- Statuses: Draft, Active, Due, Overdue, Settled, Written off, and Cancelled.
- A contract detail page with terms, schedule, ledger, attachments, and audit history.

### Contract details

Each contract records:
- Direction (LENT or BORROWED).
- Counterparty name and optional phone, email, address, and notes.
- Principal, currency, agreement date, disbursement/receipt date, start date, and maturity date.
- Interest method: no interest, fixed amount, simple interest, or reducing-balance interest.
- Annual/monthly rate or fixed interest amount; day-count convention (Actual/365, Actual/360, or 30/360).
- Payment frequency and repayment method (bullet, interest-only, equal principal, or scheduled installments).
- Late-fee terms as manually entered terms; no automatic legal interpretation.
- Optional collateral description and document attachments stored locally.

### Cash ledger

Record every real movement as a dated event:
- Disbursement / principal received.
- Principal repayment / principal recovery.
- Interest payment / interest received.
- Fee or late-fee payment / receipt.
- Waiver, write-off, correction, and reversal.

Events must be append-only in normal use. Corrections are represented by reversal/correction events so the history remains auditable. A repayment can be split between principal, interest, and fees. The user must be able to edit the allocation before posting.

### Schedule and reminders

- Generate an expected payment schedule from the contract terms.
- Show upcoming and overdue installments.
- Support partial, early, and extra principal repayments; recalculate future interest where the selected method requires it.
- Do not silently mark an installment paid based only on a due date. Only posted receipt/payment events reduce balances.
- In-app reminders for upcoming and overdue items. No external notification service is required for the first local MVP.

## Accounting and calculation rules

Keep this ledger separate from investment activities so loan principal is never mistaken for investment performance or spending.

For a **loan receivable**:
- Disbursement increases outstanding principal (an asset).
- Principal received reduces outstanding principal.
- Interest accrued is tracked separately from principal.
- Interest received reduces accrued/unpaid interest and is recognized as interest income.

For a **loan payable**:
- Funds received increase outstanding principal (a liability).
- Principal repaid reduces outstanding principal.
- Interest accrued is tracked separately from principal.
- Interest paid reduces accrued/unpaid interest and is recognized as interest expense.

Net-worth integration must count outstanding principal once: receivables as assets and payables as liabilities. Accrued interest should be a separate receivable/payable balance and must not be double-counted in the cash ledger or portfolio engine.

Use decimal-safe monetary arithmetic (integer minor units or the repository's established money type), never binary floating-point for persisted money. Persist the calculation inputs and the calculated amount for every accrual/payment so historical results remain reproducible.

Interest rules:
- No-interest contracts accrue zero.
- Simple interest is calculated on the outstanding principal for the selected day-count convention.
- Reducing-balance interest uses the principal outstanding during each accrual period.
- Fixed interest is the explicitly agreed amount; it is not inferred from a rate.
- Rounding is applied at currency minor-unit boundaries and is visible to the user.
- The app must show the formula, period, rate, day count, and rounding used for each calculated amount.
- Compound interest is not included in the first release; it requires an explicit contract setting and dedicated tests before support.

## Suggested local data model

Names are conceptual; adapt them to the existing Diesel/SQLite conventions and migration system before implementation.

### loan_contracts
- id (UUID primary key)
- direction (LENT | BORROWED)
- counterparty_name
- counterparty_contact (nullable JSON or normalized fields)
- principal_minor (integer)
- currency (ISO 4217)
- agreement_date, disbursed_at, start_date, maturity_date
- interest_method, annual_rate_bps, fixed_interest_minor
- day_count_convention, payment_frequency, repayment_method
- notes, collateral_description, status
- created_at, updated_at

### loan_events
- id (UUID primary key)
- contract_id (foreign key)
- event_date, event_type
- principal_delta_minor, interest_delta_minor, fee_delta_minor
- currency
- external_reference, notes
- reverses_event_id (nullable foreign key)
- created_at

### loan_installments
- id (UUID primary key)
- contract_id (foreign key)
- due_date
- scheduled_principal_minor, scheduled_interest_minor, scheduled_fee_minor
- paid_principal_minor, paid_interest_minor, paid_fee_minor
- status
- recalculated_at

### loan_documents
- id (UUID primary key)
- contract_id (foreign key)
- local relative path, original filename, media type, size, checksum, created_at

Add indexes on contract direction/status/maturity date, event contract/date, and installment due date/status. Enforce foreign keys and use database transactions when posting an event and updating derived balances.

## First release acceptance criteria

1. Create, view, edit, and archive a lent or borrowed contract.
2. Record disbursement/receipt and partial/full repayments.
3. Allocate a payment between principal, interest, and fees.
4. Calculate outstanding principal and unpaid interest correctly after each event.
5. Generate and recalculate a schedule for supported repayment methods.
6. Clearly flag due-soon and overdue installments without changing balances automatically.
7. Show a per-contract event history and export the register/ledger to CSV.
8. Integrate receivable/payable principal into net worth exactly once.
9. Persist all data locally in SQLite; no account, bank, or cloud connection required.
10. Unit tests cover zero interest, simple interest, reducing balance, leap years, day-count conventions, partial/early payments, overpayment rejection, rounding, reversals, and settled contracts.

## Implementation sequence

1. Inspect and reuse the repository's existing net-worth/liability primitives and database migration conventions.
2. Add SQLite migrations, Rust domain models, repository methods, and Tauri commands for contracts, events, installments, and documents.
3. Add typed frontend adapters/hooks and the lending register/detail/forms.
4. Add net-worth integration and local due/overdue indicators.
5. Add unit/integration tests, then run formatting, lint, type-check, Rust tests, and Windows x64 packaging.

Do not mark the feature complete until the persisted SQLite workflow and calculations pass tests and a Windows build succeeds.
