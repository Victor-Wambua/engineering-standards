# Wave 4 lead review (Pikipiki, Kibarua Pay, Paybill Reconcile)

Date: 2026-11-30. Reviewer: the lead. Method as in `wave-1.md` (Chromium with phone emulation at 320, 390, 768 and
1440 px; lead-verified, scripted; not a physical phone).

## Repository state

| Check | Pikipiki | Kibarua Pay | Paybill Reconcile |
|---|---|---|---|
| CI and Pages on main at final commit | green (`a894563`) | green (`ceceb0f`) | green (`1c8438a`) |
| Release, homepage, description, topics | v0.1.0, set, 10 topics | v0.1.0, set, 10 topics | v0.1.0, set, 10 topics |
| Open Dependabot PRs | none | #1 actions group, mergeable, all checks green | #1 actions group, mergeable, all checks green |

## Results

| Check | Pikipiki | Kibarua Pay | Paybill Reconcile |
|---|---|---|---|
| Overflow at 320, 390, 768, 1440 | none | none | none |
| Console errors | none | none | none |
| Hosts contacted | page's own only | page's own only | page's own only (also during matching, review and reconcile) |
| Phone banner | one line with Details | one line with Details | one line with Details |
| Core flow walked | rider (Juma) at 360: days to own 316, pay KES 510 by the in-browser simulator, "Confirming with M-Pesa" then Paid; days 315 and balance 138,210 to 137,700, exactly as the preview said; receipt R-000252, phone masked | foreman at 360: 30-worker roll marked and submitted in about two seconds; manager "To decide" queue; accountant prepared a run, a negative-net exception blocked approval, and approving as the preparer was refused with the reason | 2,000-row sample loaded; matching gave 1,391 matched, 194 suggestions, 335 no match; accepted a fuzzy suggestion with the `a` key; parked a row with a reason; reconciliation balanced to the statement total and showed the unexplained figure; exports present; close dialog states its consequences |
| Status | accepted with notes | accepted with notes | accepted with notes |

## Findings (all minor)

1. **Pikipiki:** receipt links in the rider's list are 30 px high; the brief asks for 48 px targets in the rider view.
   Also "1 contracts" (plural not handled) in the portfolio summary.
2. **Kibarua Pay:** seeded requests are stamped 07:45 to 08:00 EAT while a roll submitted just now is stamped 01:48 EAT,
   so seed data appears to be from the future. Derive seed times from the demo's clock.
3. **Paybill Reconcile:** "to the cent" on a whole-shilling figure; say "to the shilling", as the home page does.
4. **Dependabot:** Kibarua Pay #1 and Paybill Reconcile #1 are green and clean. The Paybill session reported that its
   environment denied the merge. The lead merges them once the owner agrees to Dependabot merges.

## Fixes re-checked (2026-11-30)

1. Pikipiki `9c52358`: receipt links measure 48 px at 360 px; the summary now says "1 contract". CI green.
2. Kibarua Pay `04a07a8`: seeded requests are stamped 01:08 to 01:38 EAT against a clock of 01:58, none in the future.
   CI green.
3. Paybill Reconcile `c1ce983`: "to the shilling". CI green. The v0.1.0 tag still points at `1c8438a`, so the release
   does not include this wording fix (moving a tag is the owner's call).

## Not walked by me (so not claimed)

- Pikipiki: agent contract creation, off-days, demo clock and arrears, default case with a second person, completion
  and transfer note, whether the paid-status panel is scrolled into view on a phone.
- Kibarua Pay: manager confirmation and approval, simulated payout with a rejected line, worker payslip and
  acknowledgement, print view.
- Paybill Reconcile: split dialog result, re-import of the same file after close, the 10,000-row run on the throttled
  profile, offline use, a keyboard-only pass of the whole queue.
- All three: dark mode, print, screen readers, physical devices.

## Decision

All three are accepted with notes. They are not "fully accepted" until the owner's device checklist in each repo's
`docs/ACCEPTANCE.md` is done.
