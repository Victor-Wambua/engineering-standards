# Brief 14: Sadaka (church giving)

Repo: `Victor-Wambua/sadaka`. Architecture: **Pattern A**.
Topics: `church`, `giving`, `tithes`, `nonprofit`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`.

## One line
A congregation records tithes and offerings given by M-Pesa prompt, paybill or cash into the right funds, so the treasurer can report plainly to the church without exposing any member's giving.

## Problem
Churches collect in envelopes, on a paybill and by M-Pesa to a treasurer's number. Cash is counted by one person, restricted funds (the building fund, a mission trip) get mixed with general funds, members ask for giving statements for the year and the treasurer rebuilds them by hand, and the pastor, the board and curious members all want different views of the same figures.

## Users and context
- **Treasurer** (phone and laptop, volunteer, part-time, careful with trust).
- **Cash counters** (two people at the Sunday count, on a phone or a shared laptop).
- **Finance committee and pastor** (phone; see aggregates, not individuals).
- **Member** (phone, low data): gives by prompt, asks for a statement.

## Core flows
1. **Set up**: church, funds (general, tithe, building fund, mission, benevolence; each marked restricted or unrestricted), service days, members (synthetic; member number, first name, optional phone), roles (treasurer, counter, committee, auditor).
2. **Give by prompt**: the member enters their member number or phone, picks a fund and amount, gets a prompt, receives a receipt. The amount may be split across funds in one gift (for example tithe 3,000 and building fund 1,000).
3. **Sunday cash count**: two different counters each enter the count per fund (envelopes, loose offering); the app shows agreement or a difference; only an agreed count, signed by both, becomes a cash entry; the difference goes to a review note. Envelope gifts can be attributed to a member by number; loose offering is anonymous.
4. **Paybill statement import**: paste or load a paybill CSV; match the account field to a member number or a fund code; fuzzy suggestions are suggestions only; unmatched amounts go to an exceptions queue.
5. **Funds ledger**: money in and out per fund with balances; **restricted funds cannot be spent on another purpose** (the app refuses, and moving money between funds needs a recorded approval with a reason); expenses need a proposer and a different approver.
6. **Giving statements**: a member's annual statement (their own gifts by fund, receipt numbers, no one else's), printable, on request and after identity check by member number plus phone; a treasurer can issue it too.
7. **Reports**: a monthly congregation report with **aggregates only** (total given, by fund, number of givers, average gift band, expenses by category, fund balances); a committee view of the same; an auditor's read-only ledger with masked giver identifiers.
8. **Month close** freezes the period; an audited reopen exists.

## Must / should / will not
- Must: giving privacy as a design rule: the pastor and committee **cannot** see an individual's giving (enforced on the server and tested), no giving leaderboard, no "who has not given" list; fund balances, the restricted-fund rule and the two-counter rule as pure functions with property tests (fund balances equal journal sums; no restricted fund goes negative or pays an off-purpose expense; a count counts only when two different counters agree); append-only journal and audit log; idempotent recording by gateway payment id and paybill receipt; roles enforced on the server; gapless numbered receipts; masked phones.
- Should: a visible audit of who viewed a member's giving (treasurer views are logged); a "give once more next Sunday" reminder draft (simulated); a pledge-free design (no pressure mechanics).
- Will not: recurring auto-debit (M-Pesa prompts need the member to approve each one; say so), religious advice or theology, real SMS, real money, real personal data, tax-exemption or charity-law advice (state the non-goal: a real church must follow its own governing documents and the law that applies to it).

## Data and invariants
`churches`, `funds`, `members`, `users`, `sessions`, `gifts` + `gift_lines`, `counts` + `count_entries`, `cash_entries`, `expenses`, `approvals`, `transfers`, `receipts`, `journal_entries`, `imports`, `exceptions`, `statements_issued`, `audit_log`, `periods`. Invariants as tests: fund balance = sum of its journal entries; a restricted fund balance is never negative and never pays an off-purpose expense; a cash entry has two distinct counters in agreement; receipt numbers gapless; no UPDATE or DELETE on journal, receipts or counts; a closed period is frozen.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = a short gift id, never the member's name or the fund name. Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real fund balances). `needs_review` and late success go to the exceptions queue.

## Privacy specifics
Religious belief and practice are sensitive personal data under the Data Protection Act 2019, so this project is held to a stricter bar: minimum fields (member number, first name, optional phone), synthetic names only, no household or family details, no photos, access to individual giving limited to the treasurer with a log of every view, aggregates everywhere else, retention and deletion described, a plain consent note, masked phone numbers. Say in the docs why the pastor cannot see individual giving by default and how a church could change that deliberately.

## Demo "Try this" path
1. Open the member page and give KES 1,000 split between tithe and building fund by prompt (mock success). 2. Sign in as the two counters and run the Sunday count; see a difference, resolve it. 3. Import the sample paybill statement and resolve an exception. 4. Try to pay an off-purpose expense from the building fund and be refused. 5. Switch to the pastor's view and see that no individual's giving is available. 6. Print a member's annual statement. 7. Close the month.

## Acceptance specifics (in addition to the Quality Bar)
Counter flow usable on a 390 px phone; member giving flow usable one-handed at 360 px; statement printed in print emulation; the privacy rule proven by a test that the committee and pastor roles cannot read individual giving through any route; failure modes include counters disagreeing, one person trying to be both counters, a restricted-fund overspend, a wrong member number on a paybill payment, a gift paid twice, and a callback late after month close. Demo state is per visitor: say so and provide **Reset demo**.
