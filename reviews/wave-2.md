# Wave 2 lead review (Maji Pay, Matatu Remit, Lipa Mdogo) and wave 1 re-check

Date: 2026-11-29. Reviewer: the lead. Method as in `wave-1.md`: the Chrome window could not be narrowed, so widths of
320, 390, 768 and 1440 px were checked in the same Chromium build with phone emulation (lead-verified, scripted,
Chromium; not a physical phone).

## Results

| Check | Maji Pay | Matatu Remit | Lipa Mdogo |
|---|---|---|---|
| Overflow at 320, 390, 768, 1440 | none | none | none |
| Console errors, third-party hosts | none | none | none |
| Core flow walked at 390 | customer pays KES 320, confirming then paid, receipt R-000058 | driver pays KES 1,000, confirming then paid | attendant plan agreement; arithmetic checks (18,000 + 600 = 18,600 = 3,600 + 6 x 2,500) |
| Status | accepted with notes | fixes sent back | fixes sent back |

## Findings

1. **Matatu Remit: numbers break across lines** in the "Your recent days" table at 390 px ("2,80" over "0", header
   "TARGE" over "T"). Sent back.
2. **Matatu Remit and Lipa Mdogo: the demo banner is 145 to 200 px tall** on a phone, and a stray "Ready." line sits above
   the sign-in form (the same two issues Kodi had). Sent back. Maji Pay already has a one-line banner.
3. **Matatu Remit: after Paid, the heading still reads "You owe KES 10,300".** Sent back.
4. **Matatu Remit: first load 435 KB** against a 300 KB budget (the SQLite engine). Asked to lazy-load it after sign-in or
   record the deviation.
5. **Lipa Mdogo: the customer account in the seed has only a completed plan**, so the guided "customer pays the deposit"
   path needs the attendant to create a plan first. Sent back.

## Wave 1 re-check

- Ada Fees: the parent balance page for two children fell from about 5,200 px to about 2,470 px; the banner is 45 px;
  "Show paid lines" present; no overflow.
- Kodi: the banner is one line with Details; "Ready." is no longer visible.
- Pay Link: the reset is deployed; the live demo was reset by the owner control and shows three sample links, no payments
  and an open day.

## Not yet done

Meter-reader and office flows in Maji Pay, Matatu Remit's owner and manager flows, Lipa Mdogo's customer payment and
dashboard, keyboard-only and dark-mode passes, print views, and the Dependabot pull requests the builders could not merge.

New quality-bar rules 9 to 12 in section 14 come from these findings.
