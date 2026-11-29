# Brief 5: Kibarua Pay (casual-worker pay)

Repo: `Victor-Wambua/kibarua-pay`. Architecture: **Pattern A**.
Topics: `payroll`, `casual-workers`, `attendance`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`, `ledger`.

## One line
A site foreman records who worked each day, the system works out each casual worker's pay from the agreed daily rate, advances and deductions, a second person approves the pay run, and every worker gets a plain payslip they can read on a phone.

## Problem
Construction sites, farms and small factories pay casual workers (vibarua) by the day, usually in cash on Friday or by a manager's M-Pesa transfers. Attendance is in a notebook, workers dispute days, advances are forgotten, deductions are guessed, the same worker appears twice under different spellings, and the person who writes the list also hands over the money.

## Users and context
- **Foreman or site supervisor** (phone outdoors, marks attendance morning and evening, patchy signal).
- **Site manager or accountant** (phone and laptop; approves the pay run).
- **Worker** (cheap phone, mostly low data): sees days worked, advances and what they will receive.
- **Employer or owner** (reads totals per site).

## Core flows
1. **Set up**: employer, sites, job roles with daily rates (mason, helper, guard; synthetic), workers (synthetic; a worker number, first name and phone), pay week day, overtime rule (for example 1.5 times after 8 hours; configurable), advance limit.
2. **Muster roll (foreman)**: pick the site and the day; tap each worker present, half day, absent or late with hours; works offline in the browser and is marked "not yet submitted" until sent; a day is **locked** when the manager confirms it, and a correction after that is a new entry with a reason.
3. **Two-person attendance check**: the foreman records; the site manager confirms (or flags) each day; a worker's days only count in a pay run once confirmed.
4. **Advances and deductions**: a worker requests an advance (amount, reason) through the foreman; the manager approves within the limit; deductions (tool loss, advances repaid, statutory amounts) are explicit lines with a reason; **the statutory deductions table is an editable example set labelled "illustrative, not current law"**, because rates change; the app does not give tax or labour-law advice.
5. **Pay run**: for a period the system computes each worker's gross (days times rate, overtime), deductions and net; it shows exceptions (negative net, a worker paid twice, a day not confirmed) and cannot be approved with open exceptions; the **accountant prepares and a different person approves** (two-person rule) and a frozen run cannot be edited, only reversed by a new run.
6. **Payout (simulated)**: approval produces a payout list and a file in a generic bulk-payment layout. **This project does not send money**; the demo has a simulated payout screen that marks lines "paid (simulated)", labelled clearly, and the docs explain that a real payout would use M-Pesa B2C or bank bulk payments, which are outside this project. Failures per line (wrong number, rejected) are modelled and stay in an exceptions queue.
7. **Worker view**: a worker enters their worker number and phone to see their days, rate, advances and this period's payslip; a payslip acknowledgement ("I received this") is recorded; a dispute button creates an adjustment request, never edits history.
8. **Payslip**: printable A5 and shareable summary: period, days and hours, rate, gross, each deduction with its reason, net, payout reference; no ID or bank details.
9. **Employer dashboard**: labour cost per site and week, days worked, overtime share, advances outstanding, disputes open, pay runs by state, exceptions needing a person.

## Must / should / will not
- Must: pay computation as a pure function with property tests (net equals gross minus deductions; overtime applies only above the threshold; half days; a worker is never paid twice for a day; money in whole shillings with one defined rounding rule; negative net is flagged and never paid); the two-person rules (confirm attendance, approve pay run) enforced on the server and tested, including that the same user cannot do both; append-only journal and audit log; roles (foreman, manager, accountant, worker, auditor) enforced on the server; masked phone numbers; worker identity matching suggestions never auto-merge duplicates.
- Should: a duplicate-worker detector (similar names and phone) presented as a review queue; a weekly site cost summary; a "ghost worker" check (workers with pay but no recent confirmed attendance) for the auditor.
- Will not: send real money, run statutory filings or return forms (state the non-goal), hold ID numbers or photos, biometric attendance, GPS tracking, real SMS, real personal data, legal advice on casual employment (state plainly).

## Data and invariants
`employers`, `sites`, `roles`, `workers`, `users`, `sessions`, `muster_days`, `attendance_entries`, `confirmations`, `advances`, `deductions`, `pay_runs`, `pay_lines`, `payouts`, `payslips`, `acknowledgements`, `disputes`, `adjustments`, `journal_entries`, `audit_log`, `exceptions`, `periods`. Invariants as tests: for every pay line, net = gross minus deductions; a confirmed day is counted in at most one pay run; sum of pay lines = pay run total; a pay run needs an approver different from its preparer; no UPDATE or DELETE on journal, pay runs or confirmed attendance (corrections are entries).

## Payments
Per `QUALITY-BAR.md` section 9, adapted: this project pays **out**, and the owner's gateway supports only collection by prompt, so there is no live payout and no gateway call for payouts (record this as a deviation with the reason, not as "met"). The one place a prompt could apply is a worker repaying an advance by M-Pesa: implement that as an optional flow through the gateway client exactly as in other projects (mock by default, sandbox opt-in with acknowledgement, KES 1 flat charge in sandbox), or state that it is out of scope.

## Privacy specifics
Workers' names synthetic; minimum fields (worker number, first name, phone, role); no ID numbers, no photos, no health or family details; masked phones; a worker sees only their own records; payslips shareable only by the worker; retention and deletion described; a plain note that real use needs the employer's obligations under the Data Protection Act 2019 and employment law.

## Demo "Try this" path
1. As the foreman, take the morning muster for a site and mark a half day and a late arrival. 2. As the manager, confirm the day. 3. Approve an advance request. 4. As the accountant, prepare the pay run and see an exception for a worker with a negative net. 5. Resolve it, then try to approve your own run and be refused; approve as the manager. 6. Run the simulated payout and see one rejected line. 7. As a worker, open the payslip and acknowledge it.

## Acceptance specifics (in addition to the Quality Bar)
The muster roll usable one-handed at 360 px outdoors, a 30-worker roll marked in under two minutes, offline behaviour demonstrated; the payslip readable at 320 px and printed in print emulation; pay and two-person-rule property tests present; failure modes include a duplicate worker, a day confirmed twice, a worker marked present on two sites the same day, an advance larger than pay owed, a pay run approved by its preparer, a correction after a run is frozen, and a failed payout line. Demo state is per visitor: say so and provide **Reset demo**.
