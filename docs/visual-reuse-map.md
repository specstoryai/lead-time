# Visual reuse map

The Intent Lead Time guide at `withstoa.com/guides/intent-lead-time` already contains the visual vocabulary this deck needs. Source files live in the sibling `stoa-website` repo at:

```
/Users/gdc/stoa-website/src/app/guides/intent-lead-time/
├── diagrams.tsx   # static SVG diagrams
├── metrics.tsx    # MetricTooltip + mini-SVGs
├── page.tsx       # the prose
└── toc.tsx
```

All diagrams use semantic CSS variables (`var(--accent)`, `var(--bg-secondary)`, etc.) — they lift cleanly into a new deck if you carry the Stoa tokens.

## Per-slide reuse

| Slide | Component | File:line |
|---|---|---|
| 5 — DORA blind spot | `DovetailTimeline` (Decision → Commit → Production, two-clock framing) | `diagrams.tsx:879–1011` |
| 6 — two collapses | `YesterdayDiagram` + `TodayDiagram` side by side | `diagrams.tsx:74–118`, `122–165` |
| 7 — where time lives | `IltCompositionDiagram` (four-segment stacked bar) | `diagrams.tsx:534–708` |
| 8 — sub-latency table | `MetricTooltip` w/ `IltMini` for inline definition | `metrics.tsx:7–56`, `235–332` |
| 9 — bands | `IltBandsDiagram` (log-scale Elite/High/Median/Low) | `diagrams.tsx:712–875` |
| Appendix A | `MetricTooltip` w/ `LeadTimeMini`, `IltMini` for the glossary | `metrics.tsx:68–121`, `235–332` |

## Components inventoried but not reused

- `TomorrowDiagram` (`diagrams.tsx:169–530`) — visually rich but topically about an aspirational intent-driven workflow, which is the *parent* deck's territory, not this measurement-focused one.
- `DeploymentFrequencyMini` / `ChangeFailureRateMini` / `MttrMini` (`metrics.tsx:124–399`) — useful if a slide expands DORA's four-keys context, but not load-bearing for this deck's argument.

## Stoa design tokens to carry

From `globals.css` / `stoa.css`:

- **Accent / primary:** `#4F46E5` (Aegean blue)
- **Accent hover:** `#4338CA`
- **Bg primary:** `#FAF9F7` (warm stone)
- **Bg secondary:** `#F5F3F0`
- **Bg elevated:** `#FFFFFF`
- **Text primary:** `#2D2926` (dark editorial brown)
- **Text secondary:** `#6B6560`
- **Border default:** `#E8E5E1`
- **Status fail:** `#C4504B` (terracotta)
- **Status success:** `#059669`
- **Headings:** Libre Baskerville (serif)
- **Body / UI:** system sans (Geist Sans fallback)

## Implementation note

Static SVGs lift into any rendering format (HTML deck, Keynote export, PDF). The `MetricTooltip` hover behavior requires an HTML-based deck (matching the parent `ai-product-development` deck's approach) rather than a static export — worth deciding before the deck is rendered.
