# Lead Time to Value — slide outline

**Working title:** *Lead Time to Value: Measuring the Full Pipeline in the Agentic Era*
**Audience:** Product leaders (same audience as the parent `ai-product-development` deck)
**Length:** 13 slides + 2 appendix
**Companion to:** the [Intent Lead Time guide](https://withstoa.com/guides/intent-lead-time) — visuals reused per [`../docs/visual-reuse-map.md`](../docs/visual-reuse-map.md)

---

## Thesis (one paragraph)

Software has a measurement gap, and agents just made it expensive. DORA measures `commit → production`. Value Stream Management vendors (Planview/Tasktop's Flow Time, GitLab VSA) measure `ticket → delivered`. Engineering Intelligence tools (Jellyfish, LinearB, Faros, DX) measure `ticket-in-progress → merged`. None of them measure the part product leaders actually hire for: how long it takes a decision to become realized value. That's *Lead Time to Value* — and the new bottleneck inside it is *Intent Lead Time*. Pre-agents, implementation was the bottleneck so nobody noticed. Post-agents, implementation collapsed from days to hours and the gap became the dominant term in the equation. Measuring it is genuinely hard — decisions don't have timestamps, conversations aren't events, specs aren't schemas — and that's exactly why it's a frontier problem worth a deck.

---

## 1 — Title

*Lead Time to Value: Measuring the Full Pipeline in the Agentic Era.*
Subtitle: "Why DORA, Flow Time, and DX dashboards all stop at different clocks — and what's missing in the middle."

## 2 — The question product leaders keep asking

"How fast does a decision we make on Monday become value our customer sees?" Not deploy frequency. Not story points. Not Jira cycle time. The full clock, end to end. Frame this as a question every dashboard you've bought *almost* answers.

## 3 — The genealogy of "value stream" (and why definitions don't agree)

A single horizontal timeline showing four canonical "lead time" definitions stacked, each measuring a different sub-segment of the same pipeline:

- **Lean / Reinertsen (1991)** — fuzzy front end → market
- **Flow Framework / Kersten (2018)** — request → delivered (Tasktop / Planview)
- **DORA (2014)** — commit → production
- **SEI vendors (Jellyfish, LinearB, Faros, DX, Swarmia)** — ticket-in-progress → merged

Take-home: every framework is right about its own clock; none of them measures the whole thing. Cite Kersten's *Project to Product* and Reinertsen's "fuzziness consumes time."

## 4 — Define Lead Time to Value (the umbrella)

Lead with the verbatim definition from [Farr's Oct 2025 piece](https://agilebyfarr.com/2025/10/lead-time-to-value-the-metric-that-actually-matters/) — *"the elapsed time from when work is requested until it delivers measurable value to customers or the business."*

Use Farr's five-stage breakdown as the umbrella:

`LTTV = Discovery + Development + Deployment + Adoption + Value Realisation`

The deck collapses those five stages into two halves:

- **Lead Time to Ship** = Discovery + Development + Deployment (events you can timestamp if you choose to instrument them)
- **Lead Time to Realize** = Adoption + Value Realisation (lagging outcome signals, different measurement problem)

This deck is about **Lead Time to Ship**, because that's where the bottleneck moved.

Pull-quote for the close: *"Every day a feature waits to deliver value is a day your organisation pays for work it hasn't yet benefited from."* — Farr, 2025.

## 5 — DORA's blind spot (by design, not by mistake)

**Reuse `DovetailTimeline`** from the ILT guide.

Quote directly: *"DORA's clock starts at commit. It does not start at decision, at PRD, at ticket, or at 'let's do this.'"*

Then the steel-manned reason: in 2014 nothing upstream of commit was reliably measurable for most teams. DORA was right for its decade.

## 6 — Two collapses, one hold-out

**Reuse `YesterdayDiagram` + `TodayDiagram`** side by side.

- Yesterday: every step human, implementation was the long pole.
- Today: implementation and deploy collapsed (agents + CI/CD); intent capture didn't move.
- The gap that didn't matter became the gap that matters most.

Cite the 2025 DORA report: *"AI accelerates software development, but that acceleration can expose weaknesses downstream… an increase in change volume leads to instability."* And InfoQ/Agoda (2026): *"Human authority is migrating upward in the abstraction stack — from writing code to defining and governing intent."*

## 7 — Inside Lead Time to Ship: where time actually lives

**Reuse `IltCompositionDiagram`** (the four-segment stacked bar).

Frame: *Lead Time to Ship = Intent Lead Time + DORA Lead Time for Changes.* They dovetail at the commit. No overlap, no gap. Together they measure the full ship pipeline.

## 8 — Naming the four sub-latencies of ILT

Verbatim from the guide:

| Sub-metric | Clock | What slows it |
|---|---|---|
| **Capture** | decision made → recorded | "we'll document it later" |
| **Sequencing** | recorded → ticket | triage queue, sprint cadence |
| **Pickup** | ticket → assigned | backlog prioritization |
| **Activation** | assigned → first commit | spec ambiguity |

The load-bearing claim: only **Capture** survives intent-driven workflows. When the picker is an agent, the spec *is* the assignment.

## 9 — Bands: where teams currently live

**Reuse `IltBandsDiagram`** (log-scale, Elite < 1 hr → Low > 4 wk).

Disclose the caveat the ILT guide already names — these are first-principles estimates, not benchmark data, because **no tool currently measures this**.

## 10 — Why this is a NEW HARD measurement problem

This is the slide that earns the deck. Four reasons measuring ILT is genuinely harder than measuring DORA:

- **No native event.** Commits and deploys have timestamps. "We decided" doesn't.
- **No schema.** Decisions live in Slack threads, transcripts, doc revisions, head-nods.
- **No agreed origin.** Was the decision made when it was *spoken*, *agreed*, or *captured*?
- **Causality is fuzzy.** Mapping a deployed line of code back to the decision that birthed it requires intent tracing the toolchain wasn't built for.

DORA was easy because Git is an event log. ILT is hard because product decisions aren't.

## 11 — What today's dashboards actually measure (and don't)

A clean table — vendor, clock-start, clock-stop, sees-decision-time?

| Vendor / framework | Clock starts | Clock stops | Sees decision time? |
|---|---|---|---|
| Planview / Tasktop Flow Time | value-stream entry | delivered | partial |
| GitLab Value Stream Analytics | issue created | merged | no |
| Jellyfish / LinearB / Faros / DX / Swarmia | ticket "in progress" or first commit | merged / deployed | no |
| DORA | commit | production | no |
| **Missing** | **decision** | **captured → ticketed → committed** | **—** |

Flag honestly: every vendor positions its data sources as "the value stream." Most measure post-Jira time. The pre-Jira window remains uninstrumented.

## 12 — The counter-arguments, steelmanned

- *"Value is unmeasurable."* True for outcome value; not true for ship value. Use Lead Time to Ship as the proxy clock.
- *"DORA is sufficient — don't add dashboards."* DORA's strength is its narrowness. The fix is one companion metric, not ten.
- *"VSM is vendor-speak."* Often yes. The Flow Framework is genuinely useful; most VSM dashboards are Jira rollups in Lean clothing. Argue on the merits, not the label.
- *"AI makes us faster, why measure?"* METR (July 2025) RCT: experienced devs were ~19% **slower** with AI than without, despite *believing* they were faster. Measure or kid yourself.

## 13 — The measurement that doesn't exist yet

Slide 11 showed what today's tools *do* measure. This slide names the primitives they'd have to start collecting to close the gap. Four pieces of missing schema:

- **Decision events.** A first-class timestamp for *"we decided X"* — with provenance (who, where, what was decided). Closest analog today: design-doc creation time, which conflates decision with documentation.
- **Capture latency.** The delta between `t(decision)` and `t(decision recorded as machine-readable artifact)`. Currently inferred by hand from meeting transcripts and doc revision history.
- **Intent-to-commit linkage.** A traceable edge from a deployed line of code back to the decision that birthed it. Today's "branch name in PR title" convention is the loosest possible version.
- **Decision-graph topology.** Decisions don't fire and forget — they amend, supersede, or branch each other. No mainstream PM tool models this as a graph.

This is the measurement frontier. Naming the missing schema is the precondition for anyone — vendor, framework author, or in-house team — to measure Lead Time to Value end-to-end.

---

## Appendix A — Definitions cheat sheet

One-page glossary: Lead Time to Value, Lead Time to Ship, Lead Time to Realize, Flow Time, DORA Lead Time for Changes, Cycle Time, Intent Lead Time, the four ILT sub-latencies. Cited.

## Appendix B — Receipts and sources

See [`../docs/sources.md`](../docs/sources.md). The credible references behind every claim: dora.dev, Planview Flow Framework, DORA 2024 + 2025 reports, InfoQ/Agoda piece, METR study, Reinertsen, Kersten *Project to Product*, Forrester Wave VSM Q2 2025.

---

## Editorial notes

- This deck is **purely about measurement**. No prescriptions, no take-home action items — that's the parent `ai-product-development` deck's job. This one defines the umbrella, exposes the blind spots, and names the missing schema.
- **Slides 4, 5, 7, 10** are the spine. The deck stands or falls on them: define the umbrella, expose the blind spot, place ILT inside it, name why measurement is hard.
- **Slide 11 (vendor landscape)** is the slide that will get the most pushback — and the one that will land hardest. Worth source-checking every cell.
- **Slide 13 (the measurement frontier)** mirrors slide 10. Slide 10 names *why* it's hard; slide 13 names *what schema is missing*. Together they bracket the deck's central claim.
