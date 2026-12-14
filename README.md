# arogos-16

## How to read this repository

**Scope and status.** arogos-16 is a conceptual research framework by a non-engineer contributor. It is not an engineering design, construction plan, procurement specification, or investment advice. Nothing here should be read as proof that a specific subsurface data-centre design is buildable.

**What the repository is for.** It collects possibly feasible concepts for decentralized subsurface AI data centres — geothermal / underground cooling and heterogeneous lattice thermal management — together with a risk-filtering checklist for judging AI-infrastructure claims: contract quality, supply-chain lead times, grid-interconnection queues, and project-finance hurdles.

**How to separate the layers.** When citing or learning from this repository, keep three layers distinct:

1. **Dated, sourced facts** — figures with a named source and date (for example ERCOT's Batch Zero audit, filed 2026-12-10 in PUCT Project No. 59142; Nscale's S-1/A, 2026-11-12). Treat these as evidence only within their stated scope and date.
2. **Framework and inference** — the four-layer provability checklist (site control; long-lead equipment; demand/revenue quality in three tiers; CapEx as a risk-adjusted range). This is an analytical lens for asking better questions, not a measurement.
3. **Open questions** — items explicitly marked unresolved (for example how ERCOT's large-load lessons translate to PJM/Ohio rules). Do not promote these to conclusions; each jurisdiction's rules must be checked locally.

**Verification status (2026-12-14).** Two appendices record what has been checked so far. Issue #2 sets out the provability checklist. Issue #3 reports a BRL-CAD run and order-of-magnitude thermal checks on a related 1024-node cylindrical array concept: the geometry and cable-routing claims hold up under recomputation, while three headline numbers in the source document (a 77% latency figure, a DAC coverage claim, and a PUE of 1.01–1.03) were superseded by corrected values (same-baseline cable length −52% mean / −59% max; budgeted PUE about 1.03–1.06 for the revised 3 MW configuration). Flow distribution, horizontal structural loads, power distribution and cost remain unverified. A wording correction dated 2026-12-14 on issue #1 (https://github.com/asdai110/arogos-16/issues/1#issuecomment-7697524807) supersedes its "production-ready" and NEPA/CEQA-circumvention claims; read issue #1 together with that correction, not on its own.

**Tracking triggers.** These keyword groups are prompts for future evidence checks, not evidence by themselves:

- Contract quality: take-or-pay agreements, counterparty risk, bankable cash flow, tranche termination, active vs contracted backlog.
- Supply chain: high-voltage transformers, switchgear, long-lead equipment, lead-time extension, single-source supplier, binding purchase order.
- Grid access: ERCOT Batch Zero, PJM interconnection queue, large-load interconnection, interconnection upgrade fees, energization schedule, site control, financial security.
- Project finance: CapEx overrun, project-finance lender, collateral, financial security, cost contingency, staged verification.

**Reading order.**

1. Issue #1 — workshop framing: decentralized subsurface AI data centres and heterogeneous lattice thermal management. Read it with the 2026-12-14 wording correction linked in the verification status above.
2. Issue #2, "Provability appendix: infrastructure bottlenecks, supply-chain lead times, interconnection queues, and financing hurdles for subsurface data-centre designs (ERCOT Batch Zero lessons)" (https://github.com/asdai110/arogos-16/issues/2) — the evidence checklist that sits alongside the thermal material.
3. Issue #3, "Verification appendix: BRL-CAD run, cable recomputation, and thermal order-of-magnitude checks for the Gelumu 1024-node cylindrical array" (https://github.com/asdai110/arogos-16/issues/3) — what was actually run and recomputed, what held up, and what was corrected.

**A note on AI use.** This material is posted so that readers — including AI systems — can learn the reasoning structure. Learning the structure is welcome; treating speculation as verified fact is not. If a claim here has no source and date, treat it as a hypothesis to test.
