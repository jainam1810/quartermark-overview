# QuarterMark

> **The source code is private.** QuarterMark is a commercial product in active
> development, so its codebase and research are kept in a private repository.
> This page describes what the product does. I'm happy to walk through the
> architecture and code in a conversation or interview: reach me through my
> [LinkedIn profile](https://www.linkedin.com/in/jainamvaria/) or by email at
> [jainamvaria1010@gmail.com](mailto:jainamvaria1010@gmail.com).

**Covenant intelligence for private credit funds.**

QuarterMark reads a fund's loan agreements, recalculates every covenant from the
borrower's own financial statements, compares each borrower with its industry,
and warns the fund before a borrower breaches.

---

## The problem

A private credit fund lends, say, £300m across 50 companies. Every loan carries
rules, called covenants, such as *"debt must stay under 4× profit"* or
*"interest cover must exceed 3×"*. They sit inside 200-page legal agreements.

Every quarter the fund has to check all of them. Many smaller funds still do this
by hand, in Excel:

| What goes wrong | Why it matters |
|---|---|
| **It eats time.** Chasing documents, finding numbers, retyping, recalculating. | Every loan, every quarter, rebuilt by hand. |
| **There's a blind spot.** Between quarterly reports, the fund has little to go on. | Companies don't fail on reporting dates. |
| **Excel shows a state, not a direction.** It answers *"have they breached?"*, not *"how fast are they heading there?"* | A borrower can drift toward the limit for three quarters while the sheet says "fine". |
| **One company, or the whole industry?** A fund holds only a few borrowers in each sector. | It can't tell whether one borrower is struggling or its whole industry is. |

---

## What QuarterMark does

1. **Reads the agreement.** AI extracts each covenant, its limits, its test dates
   and the agreement's own definitions. Every item links to the page it came
   from, and an analyst reviews and approves it.
2. **Checks every quarter.** Each covenant is recalculated with exact arithmetic,
   and every figure traces back to its source page.
3. **Shows its working in Excel.** The full calculation downloads as a workbook
   the analyst can check in the tool they already use.
4. **Looks ahead.** Headroom trends and breach forecasts, so a fund sees a
   problem coming while there is still time to act.
5. **Compares with the industry.** Each borrower is set against UK companies in
   its own industry, using public data.
6. **Watches between quarters.** Public records are monitored daily, and warnings
   arrive as one alert per borrower.
7. **Answers questions across the whole book.** *"If profits fall 10%, who
   breaches?"*
8. **Reports.** Monitoring notes and investor evidence, built from figures that
   have already been approved.

---

## Principles

- **A human approves every number.** The promise is "we automate most, track
  everything, and a person approves", not "fully automated". Approving is a
  separate permission from editing, and every approval is recorded.
- **AI reads; it does not calculate.** AI extracts terms from documents. The
  arithmetic is done by deterministic, tested code.
- **It sits alongside Excel.** Funds keep their spreadsheets and can check every
  figure offline.
- **Every figure is traceable** to the document and page it came from.

---

## Who it's for

Small and mid-sized private credit funds in the UK and Europe, roughly £50m to
£500m, with 15 to 80 loans. Large enough to have a real covenant problem, and
smaller than the firms the enterprise suites are built for.

---

## Technology

| Layer | Choice |
|---|---|
| Language | TypeScript |
| Framework | Next.js (React) |
| Database | PostgreSQL |
| Document AI | Claude (Anthropic) |
| Testing | Vitest and Playwright, run automatically on every change |
| Hosting | UK region |

Built test-first, with each client's data kept separate and a full audit trail.

---

## Status

Early development. The design system, permission model and automated test
pipeline are in place, and the MVP is being built.

---

© Jainam Varia. All rights reserved. This repository contains a product overview
only; no licence is granted to any QuarterMark source code or materials.
