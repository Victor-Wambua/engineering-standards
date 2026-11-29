# Wave 3 lead review (Harambee, Sadaka, Ushuru)

Date: 2026-11-29. Reviewer: the lead. Method as in `wave-1.md` (Chromium with phone emulation at 320, 390, 768 and
1440 px; lead-verified, scripted; not a physical phone).

## Deployment

Harambee is a Worker project, so the lead deployed it: `https://harambee.victorwambua004.workers.dev` (D1 database,
migrations, seed, five secrets, a gateway key created for this app). **The Cron Trigger was refused**: the Cloudflare
free plan allows 5 per account and the account was already at 5 (gateways, KioskPay, Pay Link). So the nightly demo reset,
the retention job and the re-check of unwatched payments are **not running**. The sample drives were seeded once by the
operator reset. The banner says "resets nightly", which is not true until a trigger is available (see Open).

## Results

| Check | Harambee | Sadaka | Ushuru |
|---|---|---|---|
| Overflow at 320, 390, 768, 1440 | none | none | none |
| Console errors, third-party hosts | none | none | none |
| Phone banner | one line with Details | one line with Details | one line with Details |
| Core flow walked at 390 | public drive page; KES 500 paid through the live mock gateway: "Check your phone" with a countdown, then Paid, receipt | gift of KES 1,000 (in-browser simulator): confirming, then recorded, receipt R-000078, shown as anonymous | collector round: 36 stalls grouped by section with unpaid, paid and cash totals, large targets |
| Status | accepted with notes; **banner claim to fix** | accepted with notes | accepted with notes |

## Findings

1. **Harambee: "Shared demo, resets nightly" is untrue** while no cron runs. Either get a trigger or change the wording
   to "reset by the owner".
2. **Ushuru: the stall-number hint "like A12"** gives "There is no such stall in that market" in the default market.
   Use a stall that exists, or remember the last market. Minor.
3. Not yet walked by me: Sadaka's counter and privacy views, Ushuru's supervisor, banking and verify pages, Harambee's
   committee desk and approvals, the keyboard-only and dark-mode passes, print views.

## Open

Cloudflare free-plan cron limit (5 per account) now blocks Harambee's schedule and the sandbox variants of Pay Link and
Harambee. Options: Workers Paid plan; free a trigger on another Worker; or a scheduled GitHub Action that calls an
authenticated maintenance route.
