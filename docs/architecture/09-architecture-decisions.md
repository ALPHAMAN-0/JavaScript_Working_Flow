# 9. Architecture decisions

Every decision record lives in [docs/adr/](../adr/README.md). The index there is the full list. This section links the records.

| ADR | Title | Status | Section it affects |
|-----|-------|--------|--------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | All sections |
| [0002](../adr/0002-use-vanilla-web-stack.md) | Use a vanilla HTML, CSS and JavaScript stack with no build step | accepted | 2, 4, 7 |
| [0003](../adr/0003-simulate-engine-from-parsed-source.md) | Simulate the runtime from parsed source instead of running the user code | accepted | 4, 5, 6, 8 |
| [0004](../adr/0004-precompute-steps-and-play-back.md) | Precompute all simulation steps and play them back | accepted | 4, 5, 6 |
| [0005](../adr/0005-global-namespace-with-ordered-script-tags.md) | Use one global namespace and ordered script tags for modules | accepted | 2, 5, 7 |

All five records are backfilled from the code. Only ADR-0001 has a date. The others show `unknown`, because the repository has no record of when each decision was made.
