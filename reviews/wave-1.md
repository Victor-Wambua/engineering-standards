# Wave 1 lead review (Ada Fees, Kodi, Pay Link)

Date: 2026-11-29. Reviewer: the lead.

## How this was checked, and what that does and does not cover

- Chrome (the real browser) opened Ada Fees at desktop size. Its window could not be made narrower than the
  screen (the page still saw a 1,707 px viewport), so 390 and 768 px were **not** checked in Chrome itself.
- Those widths were checked in the same Chromium build used by the projects' own tests, with phone emulation
  (touch, mobile viewport), at 390, 768 and 1440 px. Label: **lead-verified, scripted, Chromium**. Not a physical
  phone.
- Checked at each width on every project: horizontal overflow, console errors, hosts contacted.
- Core flows walked by me at 390 px: Ada Fees (parent balance, prompt, paid, receipt), Kodi (sign in, overview),
  Pay Link (seller signs in, makes a link, buyer pays it, paid with receipt code).
- Not walked by me yet: Kodi's tenant payment and arrears flows, Ada Fees' bursar import, light and dark
  comparison, print views, keyboard-only pass.

## Results

| Check | Ada Fees | Kodi | Pay Link |
|---|---|---|---|
| Horizontal overflow at 390, 768, 1440 | none | none | none |
| Console errors | none | none | none |
| Third-party hosts contacted | none | none | none |
| Core flow at 390 px | paid, receipt R-000147 | overview readable | paid, receipt code shown |
| Status | accepted with notes | partly reviewed | **not accepted** until the reset below is fixed |

## Findings

1. **Pay Link: no demo reset (blocking).** The live demo is one shared database. It still holds test links from
   the build (one is named "test"), and "Close the day" cannot be undone, so any visitor can freeze the demo for
   everyone. Sent back to the builder: nightly reset, an owner-only reset control in demo mode, tests, docs.
2. **Ada Fees: the parent balance is too long on a phone.** Two children make a page about 5,200 px tall, because
   every term and fee head is a six-line block, including lines that are fully paid. Suggest grouping by term and
   collapsing fully paid lines. Not blocking.
3. **Ada Fees and Kodi: the demo banner takes about 155 px at 390 px**, close to a fifth of the screen above the
   fold. Suggest a one-line banner with a "Details" control. Not blocking.
4. **Kodi: a stray "Ready." status line** sits above the sign-in form. Cosmetic.

## Open

Finish Kodi's payment and arrears flows, Ada Fees' bursar import and print, a keyboard pass and a dark-mode pass
on all three, then re-check Pay Link after its reset ships.
