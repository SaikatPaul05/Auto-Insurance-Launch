# New Auto Insurance Product Launch: Product Owner Proposal

A launch proposal for a new private-car motor insurance product in India. I wrote it for a Product Owner take-home assessment. The proposal covers the MVP definition, stakeholder alignment, the customer journey and operating model, the delivery and rollout plan, success metrics and risks, and a response to a stakeholder challenge.

**Author:** Saikat Paul

## Recommendation in brief

Launch a **capped own-damage (OD) renewal pilot** through **one channel** in selected PIN codes of **one city**, preparing **Bengaluru first**. Keep **liability-only (third-party) cover available from day one**. Open sales only after a **Month 9 go/no-go** that requires Claims, Billing and Finance to be ready on day one. Bring in package renewals, the new-car dealer pilot, telematics and a second city later, and only once each passes its own readiness checks.

## Files in this repository

| File | What it is | Best for |
|---|---|---|
| [`New Product Launch Proposal - Saikat Paul.xlsx`](New%20Product%20Launch%20Proposal%20-%20Saikat%20Paul.xlsx) | The full working analysis: 7 main tabs and 4 appendix tabs | Detailed review and the reasoning behind each decision |
| [`New Product Launch Proposal - Saikat Paul.pptx`](New%20Product%20Launch%20Proposal%20-%20Saikat%20Paul.pptx) | A 19-slide presentation: a 10-slide main deck and a 9-slide appendix, with speaker notes | The walkthrough and a quick overview |

**Suggested reading order:** read the presentation first for the story, then the spreadsheet for detail. Each slide names its workbook tab in the small heading above the slide title (for example "4 · Delivery plan").

---

## The spreadsheet (`.xlsx`)

The workbook is the source of all the content. The presentation summarises it.

### Main tabs

| Tab | Contents |
|---|---|
| **1. Problem, MVP & Objectives** | Product and launch objectives, expansion criteria, recommended scope by segment (Day one / Later / Deferred), the customer problem, what it costs the business today, what good looks like in 12 months, and assumptions with how each will be validated |
| **2. Stakeholder Alignment** | Seven stakeholder groups: what each needs from the MVP, the likely disagreement, how the Product Owner builds alignment, the decision or evidence required, and the decision owner. Also a three-step approach to the hardest conflict |
| **3. Customer Journey & Op. Model** | The end-to-end journey (find renewals → quote → pay → issue → change → claim → settle → recover from an outage), with the systems, manual work at MVP, handoffs and accountable team at each step. Also how day-to-day work changes for underwriters, the service desk and claims handlers |
| **4. Delivery plan & Rollout** | Nine-month plan by workstream, release controls by phase (dependencies, sign-off, rollback, hypercare, regression testing), critical path and accountability, release checkpoints, and outside dependencies with their impact if late and the fallback |
| **5. Success Metrics and Risks** | Product, operational, financial and go-live metrics with definitions, baselines, targets and owners. Also the top seven launch risks with mitigations, escalation triggers and responses |
| **6. Response to Head of Auto** | A one-page response to the sponsor's proposed plan: what I would keep, what concerns me, and what I would propose instead |
| **7. AI Working Journal** | How I used AI tools: where I directed the work, and which AI output I challenged or corrected, with reasons and results |

### Appendix tabs

| Tab | Contents |
|---|---|
| **Appendix A – Segment Trade-offs** | Benefits, costs and risks, and when to expand, for seven segments (renewal OD or package, new-car OD, liability-only, two-wheelers, commercial owner-operators, fleets, telematics) |
| **Appendix B – City Comparison** | A 10-city day-one market screen (vehicle counts, cashless repair leads, drive times, city costs to validate), planning assumptions, the decision rule, the evidence needed before choosing a second city, and sources S1–S34 |
| **Appendix C – Launch Tasks** | 21 launch tasks (shared S01–S09, renewal OD A01–A06, liability-only D01–D06). For each: lead and interaction points, friction, the decision needed, downstream work across systems, and the assumption to validate |
| **Appendix D – First 90 Days** | The shared systems release calendar and cross-system dependencies, how the Product Owner coordinates teams without managing them, and the plan for the first 90 days after the first live sale |

---

## The presentation (`.pptx`)

Widescreen (16:9). Every slide has speaker notes with a suggested talk track.

### Main deck (slides 1–10)

| # | Slide | Workbook tab |
|---|---|---|
| 1 | Title and the recommendation in one line | — |
| 2 | The renewal problem, its cost, and what good looks like in 12 months | 1 |
| 3 | MVP scope and prioritisation | 1 |
| 4 | Stakeholder alignment, decision rights and the toughest conflict | 2 |
| 5 | End-to-end customer journey and operating model changes | 3 |
| 6 | Nine-month delivery plan, critical path and release checkpoints | 4 |
| 7 | Deployment and rollout: release window, go/no-go, rollback, hypercare and outside dependencies | 4 |
| 8 | Success metrics, pause trigger and top risks | 5 |
| 9 | Response to the Head of Auto Product | 6 |
| 10 | AI working journal | 7 |

### Appendix (slides 11–19)

| # | Slide | Workbook tab |
|---|---|---|
| 11 | Appendix divider | — |
| 12 | Segment trade-offs | Appendix A |
| 13–14 | City comparison and evidence needed before choosing a second city | Appendix B |
| 15–17 | Launch tasks: shared, renewal OD and liability-only | Appendix C |
| 18–19 | Shared release calendar, coordination cadence and first 90 days | Appendix D |

The slides shorten the workbook's wording to fit. Where the two differ in detail, the workbook is the fuller version.

---

## Assumptions and caveats

- **Illustrative scenario.** The proposal models a new insurer launching in India. The licensed entity, start date and regulatory obligations would need to be confirmed with Compliance.
- **Public data only.** City figures in Appendix B come from public sources (cited S1–S34). They use different dates, vehicle classes and boundaries, so they show market scale only. Reachable renewals, signed garage capacity and local costs are **unverified** and must be confirmed before ranking cities.
- **Proposed targets.** Service targets such as 2 working hours to assign a claim and 4 working hours for an initial cashless decision are proposals to confirm in drills. Commercial baselines are set from a matched cohort or from the first capped cohort.
- **AI-assisted.** I used AI tools to help prepare this work. The AI Working Journal (tab 7, slide 10) records where I directed, challenged or overrode the output.

## Opening the files

- **Spreadsheet:** Microsoft Excel, Google Sheets, Apple Numbers or LibreOffice Calc. GitHub cannot preview `.xlsx` files, so download the file to view it.
- **Presentation:** Microsoft PowerPoint, Keynote, Google Slides or LibreOffice Impress. GitHub cannot preview `.pptx` files either. The deck uses Cambria and Calibri, which come with Microsoft Office. Other apps may substitute similar fonts.

## Glossary

| Term | Meaning |
|---|---|
| OD | Own-damage cover: damage to the policyholder's own vehicle |
| TP | Third-party (liability) cover, required by law in India |
| PAS | Policy Administration System |
| CUO | Chief Underwriting Officer |
| IDV | Insured Declared Value |
| NCB | No-claim bonus |
| VIN | Vehicle Identification Number |
| RTO | Regional Transport Office |
| IBNR | Claims incurred but not yet reported |
| T | The date of the first live sale |
