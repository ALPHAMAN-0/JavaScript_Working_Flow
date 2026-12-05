# 9. Architecture Decisions

Every decision record lives in [docs/04-adr](../04-adr/README.md). The index there is the full list. This section links each record and says which other sections it affects.

| ADR | Title | Status | Date | Sections affected |
|-----|-------|--------|------|-------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-06 | All sections |
| [0002](../04-adr/0002-use-vanilla-web-stack.md) | Use a Vanilla HTML, CSS and JavaScript Stack with No Build Step | accepted | 2026-03-07 | 2, 4, 7 |
| [0003](../04-adr/0003-simulate-engine-from-parsed-source.md) | Simulate the Runtime from Parsed Source Instead of Running the Learner's Code | accepted | 2026-03-07 | 3, 4, 5, 6, 8 |
| [0004](../04-adr/0004-precompute-steps-and-play-back.md) | Precompute All Simulation Steps and Play Them Back | accepted | 2026-03-07 | 4, 5, 6 |
| [0005](../04-adr/0005-global-namespace-with-ordered-script-tags.md) | Use One Global Namespace and Ordered Script Tags for Modules | accepted | 2026-03-07 | 2, 5, 7 |

The dates are the earliest git evidence for each decision. ADR-0002 to ADR-0005 were backfilled from the code, so their reasons are partly inferred. Each record marks the inferred points.

**Evidence:** `docs/04-adr/README.md`, `docs/04-adr/0001-use-markdown-architectural-decision-records.md` to `docs/04-adr/0005-global-namespace-with-ordered-script-tags.md`
