# Sources

Every load-bearing claim in [`slides/outline.md`](../slides/outline.md) traces to one of these. Vendor sources are flagged.

## Lead Time to Value — canonical definitions

- [Agile by Farr — *Lead Time to Value: The Metric That Actually Matters* (Oct 2025)](https://agilebyfarr.com/2025/10/lead-time-to-value-the-metric-that-actually-matters/) — used as the primary verbatim source on slide 4. Defines LTTV as *"the elapsed time from when work is requested until it delivers measurable value to customers or the business"* and breaks it into five stages: Discovery, Development, Deployment, Adoption, Value Realisation. The deck collapses these five into two halves (Lead Time to Ship + Lead Time to Realize).
- [Flow Time vs. Lead Time — Tasktop / Planview blog](https://blog.planview.com/flow-time-vs-lead-time/) *(vendor)*
- [Planview — Flow Framework](https://www.planview.com/products-solutions/solutions/value-stream-management/use-cases/flow-framework/) *(vendor)*
- Mik Kersten, *Project to Product* (2018) — origin of the Flow Framework; defines Flow Time as "first active state → available to customer."
- [Forrester Wave: Value Stream Management Solutions, Q2 2025](https://www.planview.com/products-solutions/solutions/value-stream-management/) *(vendor announcement)*

## DORA

- [dora.dev — DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/) — canonical definition of Lead Time for Changes (commit → running in production).
- [GitLab Docs — DORA metrics](https://docs.gitlab.com/user/analytics/dora_metrics/)
- [Aviator — Everything Wrong with DORA Metrics](https://www.aviator.co/blog/everything-wrong-with-dora-metrics/) — credible critique of clock-start-at-commit and gameability.
- [DX — 2024 DORA report summary (Laura Tacho)](https://getdx.com/blog/2024-dora-report-summary-laura-tacho/) — AI adoption associated with ~1.5% throughput decrease, ~7.2% stability decrease; mechanism: larger batch sizes.
- [Google Cloud — Announcing the 2025 DORA Report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- [DORA — State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/) — introduces AI Capabilities Model (7 capabilities) and 7 team archetypes; tacit acknowledgement that the original four metrics no longer carry the load.

## Agents shifted the bottleneck upstream (2025–2026)

- [InfoQ — AI Coding Assistants Haven't Sped up Delivery Because Coding Was Never the Bottleneck (Stiller, 2026)](https://www.infoq.com/news/2026/03/agoda-ai-code-bottleneck/) — Agoda's Leonardo Stern: *"Human authority is migrating upward in the abstraction stack — from writing code to defining and governing intent."* Faros data: 21% more tasks completed and 98% more PRs merged, yet PR review time +91%.
- [The New Stack — Context is AI coding's real bottleneck in 2026](https://thenewstack.io/context-is-ai-codings-real-bottleneck-in-2026/)
- [Faros AI — 2025 DORA Report Key Takeaways](https://www.faros.ai/blog/key-takeaways-from-the-dora-report-2025) *(vendor)* — incidents per PR up 242.7%; reports the constraint shifting to review/integration/deployment.
- [Anthropic — 2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf)

## The non-vendor counter-evidence

- [METR — Measuring the Impact of Early-2025 AI on Experienced OSS Developer Productivity (July 2025)](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) — RCT-style study; experienced devs ~19% *slower* with AI than without, despite believing they were faster. Strongest available counter to vendor productivity claims, indirect support for "the constraint isn't typing speed."

## Fuzzy front end (pre-software lineage)

- Smith & Reinertsen, *Developing Products in Half the Time* (1991) — defines the fuzzy front end; *"fuzziness consumes time."*
- Reinertsen, *Principles of Product Development Flow* — the canonical text on flow in non-software product development.
- [Black Swan Farming — Fuzzy Front End](https://blackswanfarming.com/fuzzy-front-end/)
- [MIT Sloan — Integrating the Fuzzy Front End of New Product Development](https://sloanreview.mit.edu/article/integrating-the-fuzzy-front-end-of-new-product-development/)
- Robert G. Cooper — Stage-Gate framework (1990s).

## Intent Lead Time (the existing argument)

- [Intent Lead Time guide — withstoa.com](https://withstoa.com/guides/intent-lead-time)
- [Beyond Code-Centric whitepaper (SpecStory, 2025)](https://specstory.com/whitepapers/beyond-code-centric-specstory-2025.pdf)
- Sibling repo: `/Users/gdc/ai-product-development` — parent deck and source data (168 design docs, 177 implementation docs, 7 months of Stoa repo activity).
