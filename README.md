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

## Features

**Covenant monitoring**

| Feature | What it does |
|---|---|
| **AI covenant extraction** | Reads the credit agreement and pulls out every covenant, limit, test date and definition, each linked to its source page |
| **Human approval gate** | An analyst reviews and approves every extracted term; approving is a separate permission from editing |
| **Independent recalculation** | Recalculates every covenant each quarter with exact arithmetic, on the agreement's own definitions |
| **Page-level traceability** | Click any figure to open the exact page it came from |
| **Excel backtest workbook** | The full calculation downloads as a workbook, so analysts can check every number in Excel |
| **Day-one covenant history** | Rebuilds past quarters from earlier compliance certificates, so trends are available from the first week |
| **Amendments and waivers** | When an agreement is renegotiated, the new terms apply from their date and the old ones stay on record. Waivers are logged against the test they cover |

**Forecasting and risk**

| Feature | What it does |
|---|---|
| **Breach forecasting** | Shows how close each borrower is to a breach and when it could happen, while there is still time to act |
| **Headroom and step-down tracking** | Tracks headroom over time and flags when a covenant limit is due to tighten |
| **Equity cure sizing** | Estimates what it would take to put a breached covenant right |
| **Industry benchmarking** | Compares each borrower with UK companies in its own industry, using public data |
| **Portfolio stress testing** | *"If profits fall 10%, who breaches?"* answered across the whole loan book, in plain English |

**Early warning**

| Feature | What it does |
|---|---|
| **Public-record monitoring** | Watches Companies House and The Gazette daily for new charges, director changes, overdue accounts and insolvency notices |
| **Combined borrower alerts** | One alert per borrower that brings every warning sign together, each linked to its source |

**Workflow and reporting**

| Feature | What it does |
|---|---|
| **Borrower chasing** | A reporting calendar with automatic reminders when a borrower's documents are due or late |
| **Quarterly monitoring notes** | Drafts each borrower's quarterly note from approved figures, for the analyst to edit and sign off |
| **Investor evidence pack** | One-click proof for investors of every covenant tested, who approved it and when |
| **Full audit trail** | A permanent record of every approval, figure and version |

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
