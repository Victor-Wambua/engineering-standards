# Brief 4: Matatu Remit (daily target remittance)

Repo: `Victor-Wambua/matatu-remit`. Architecture: **Pattern A**.
Topics: `matatu`, `fleet`, `transport`, `remittance`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`.

## One line
A vehicle owner sets a daily target, the crew remits it by M-Pesa prompt at the end of the day, and shortfalls, fuel and repair deductions and the weekly settlement are tracked in one clear ledger.

## Problem
Owners of matatus, buses and delivery vans usually agree a daily target with the driver (for example KES 3,000 a day, no Sundays). Crews remit by sending money to the owner or by cash, the owner tracks it in a notebook, shortfalls are argued about, fuel and repair costs are deducted from memory, and the owner of several vehicles cannot tell which vehicle is making money.

## Users and context
- **Owner** with 1 to 20 vehicles (phone, away from the vehicles, wants a morning summary).
- **Driver or crew** (cheap phone, end of a long shift, wants to see what they owe and pay in a few taps).
- **Fleet manager or accountant** for larger owners (laptop, reconciles the week).

## Core flows
1. **Set up**: vehicles (plate, route, capacity), crews (driver and conductor, synthetic names) assigned to a vehicle, daily target per vehicle, off days and public holidays, a weekly day for settlement.
2. **Daily remittance by prompt**: the crew opens their view, sees the target and what they have already remitted today, enters the amount and their phone, gets a prompt, and receives a receipt. Part payments in the day are allowed.
3. **Daily close**: at a set time each day's expected target is compared with remitted; the difference becomes a shortfall or a surplus. A shortfall carries forward as arrears under the owner's rule (carry in full, carry up to a cap, or forgive with a reason). A surplus is a visible credit and never silently consumed.
4. **Deductions and allowances**: fuel, repairs, police fines and parking are recorded by the crew with an amount, a reason and a photo placeholder (no real photos in the demo); the owner approves or rejects; an approved one reduces what the crew owes that day and is shown on the statement.
5. **Off days and breakdowns**: a vehicle marked "in the garage" for a date range has no target for those days; an incomplete day (breakdown at noon) has a pro-rata or reduced target by owner decision recorded with a reason.
6. **Weekly settlement statement**: per vehicle and per crew: targets, remitted, deductions, waived, carried; printable and shareable; both sides see the same numbers.
7. **Owner dashboard**: today's collections per vehicle (remitted against target, with the shortfall in numbers), week and month trends, best and worst vehicle, crews with repeated shortfalls, deductions as a share of income, exceptions, and a missing-remittance list at the cut-off time.
8. **Disputes**: a crew can query a day; the owner resolves it with a note that creates an adjustment entry (never edits history).

## Must / should / will not
- Must: target and settlement maths as pure functions with property tests (carry-forward and caps are deterministic; waived plus remitted plus carried plus deducted equals expected; a crew's balance never silently changes); append-only journal; idempotent recording by gateway payment id; roles (owner, manager, crew) enforced on the server code; audit log of approvals, waivers and target changes; a target change takes effect from a stated date and never rewrites past days.
- Should: a crew sees only their own vehicle and balance; reminders drafted (not sent; simulated) when the cut-off passes; an end-of-week "all settled" state.
- Will not: GPS tracking, vehicle telematics, NTSA or SACCO integrations, payroll or employment-law advice (state the non-goal: the app records an owner-crew agreement and does not judge it), real SMS, real money, real personal data.

## Data and invariants
`owners`, `vehicles`, `crews`, `assignments`, `targets` (effective-dated), `calendar_days`, `remittances`, `deductions`, `daily_closes`, `carries`, `adjustments`, `waivers`, `receipts`, `journal_entries`, `disputes`, `audit_log`, `weeks`. Invariants as tests: for every closed day, expected = remitted + approved deductions + waived + carried (sign-aware); a crew's running balance equals the sum of its journal entries; receipt numbers gapless; no UPDATE or DELETE on journal, receipts or daily closes (a correction is a new entry); a settled week is frozen and can only change by an audited reopen.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = a short remittance id (never the crew's name). Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real balances). `needs_review` and late success go to the exceptions queue; a late success after a daily close becomes an adjustment on the next day, never a rewrite of the closed day.

## Privacy specifics
Crew names and plates synthetic; minimum personal fields; masked phone numbers; a plain note that real use needs consent from crews and compliance with the Data Protection Act 2019; no location data.

## Demo "Try this" path
1. Open the owner dashboard and see which vehicles are short today. 2. Switch to a crew view, remit KES 2,000 by prompt (mock success) and watch "confirming" then paid. 3. Submit a fuel deduction as the crew and approve it as the owner. 4. Close the day and see the shortfall carry under the owner's rule. 5. Open the weekly settlement statement and print it. 6. Resolve a disputed day with an adjustment.

## Acceptance specifics (in addition to the Quality Bar)
The crew view usable one-handed at 360 px in sunlight contrast; the owner dashboard readable on a 390 px phone as well as desktop; settlement and journal property tests present; printed statement reviewed in print emulation; failure modes include a double tap on Pay, a callback arriving after daily close, a target changed mid-week, a vehicle in the garage, a deduction rejected after the day closed, and two crews on one vehicle in a day (shifts). Demo state is per visitor: say so, provide **Reset demo**, and explain that owner and crew views run in one browser because this is a static demo.
