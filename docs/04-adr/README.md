# Architecture Decision Records

This folder records the significant technical decisions of the JavaScript Engine Debugger Visualizer in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-06 |
| [0002](0002-use-vanilla-web-stack.md) | Use a Vanilla HTML, CSS and JavaScript Stack with No Build Step | accepted | 2026-03-07 |
| [0003](0003-simulate-engine-from-parsed-source.md) | Simulate the Runtime from Parsed Source Instead of Running the Learner's Code | accepted | 2026-03-07 |
| [0004](0004-precompute-steps-and-play-back.md) | Precompute All Simulation Steps and Play Them Back | accepted | 2026-03-07 |
| [0005](0005-global-namespace-with-ordered-script-tags.md) | Use One Global Namespace and Ordered Script Tags for Modules | accepted | 2026-03-07 |

The dates are the earliest git evidence for each decision. ADR-0002 to ADR-0005 were backfilled from the code, so their reasoning is partly inferred. Each one says which points are inferred. [template.md](template.md) is the blank MADR template.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Numbers only go up.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the rest of the old ADR.
