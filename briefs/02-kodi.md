# Brief 2: Kodi (rent collection and arrears)

Repo: `Victor-Wambua/kodi`. Architecture: **Pattern A**.
Topics: `rent`, `property-management`, `mpesa`, `kenya`, `arrears`, `typescript`, `hono`, `sqlite`, `pwa`, `ledger`.

## One line
Rent collected by M-Pesa prompt, matched to the right unit and month, with arrears ageing and plain tenant statements, so a landlord or agent always knows who has paid.

## Problem
Landlords and small agents track rent in WhatsApp, notebooks and statements. Partial payments, deposits, water and service charges and mid-month payments make it hard to say who owes what, and disputes rely on memory.

## Users and context
- **Landlord or agent** managing 5 to 200 units (phone and laptop, English and Kiswahili speaking, mostly on mobile data).
- **Caretaker** who records cash and chases tenants (phone only).
- **Tenant** (phone): sees what is due, pays by prompt, gets a receipt and statement.

## Core flows
1. **Set up**: properties, units (rent amount, deposit, service charges), tenants and leases (start, end, due day, grace days), synthetic data only.
2. **Monthly run**: generate rent invoices for the month (rent plus configured charges), including pro-rata for a mid-month start.
3. **Tenant pays by prompt**: choose the unit, see the balance, pay in full or part; the payment is allocated oldest charge first; receipt issued.
4. **Statement import**: load a paybill or till statement; match by account (unit code) and phone; fuzzy suggestions are never auto-applied; exceptions queue.
5. **Arrears ageing** (current, 1-30, 31-60, 61-90, 90+ days) per tenant and per property, with a collection list and a reminder draft (not sent).
6. **Deposits** held as a liability; deductions require a reason and itemised evidence; refund on exit as a new entry.
7. **Late fees** configurable (flat or percent, grace days, cap) applied by an explicit monthly step the landlord confirms, never silently.
8. **Owner statement** for agents: collected, commission, expenses, net remitted per property per month; expense log with receipts as text.
9. **Lease events**: expiring leases list, vacancy, notice templates (plain language, not legal advice).

## Must / should / will not
- Must: allocation as pure, property-tested functions (oldest charge first, partial payments, credits, no double allocation, deterministic); append-only journal; idempotent recording by gateway payment id and statement receipt; roles (owner, agent, caretaker, tenant view) enforced in server code; audit trail.
- Should: multi-property filters, tenant statement print (A4) and share text; "rent due in 3 days" reminder drafts.
- Will not: automate evictions or legal notices, give legal advice, send real SMS, hold real money, or store real tenants' data. State these non-goals. Fair-process wording for arrears (offer a payment plan option; no threatening language).

## Data and invariants
`properties`, `units`, `tenants`, `leases`, `charges`, `invoices`, `payments`, `allocations`, `deposits`, `late_fee_runs`, `expenses`, `journal_entries`, `audit_log`, `imports`, `exceptions`. Invariants: balance = charges - allocations - waivers; deposit liability balances; allocations sum to payments; journal balances; append-only constraints.

## Payments
Per `QUALITY-BAR.md` section 9; reference = short request id; mock default; sandbox opt-in with gate and flat KES 1.

## Privacy specifics
Synthetic tenants; masked phone numbers; tenant statements show only the tenant's own data; explain retention; no ID numbers.

## Demo "Try this" path
1. Owner dashboard: see arrears ageing. 2. Tenant view: pay KES 8,000 of KES 15,000 by prompt and see the partial allocation. 3. Import the sample statement and resolve an exception. 4. Run the late-fee step with confirmation. 5. Record a deposit deduction. 6. Print the owner statement.

## Acceptance specifics
Caretaker flow usable one-handed at 360 px; ageing and owner statement tables reviewed at 320 (card layout) and 1440; print styles reviewed; failure modes include wrong unit code, two tenants paying one unit, duplicate receipt, payment after lease end, late callback after month close.
