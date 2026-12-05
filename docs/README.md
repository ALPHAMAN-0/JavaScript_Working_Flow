# JavaScript Engine Debugger Visualizer: documentation

The JavaScript Engine Debugger Visualizer is a static web page that teaches how the JavaScript runtime works. A learner writes JavaScript, and the page shows the call stack, the Web APIs, the microtask and callback queues and the event loop, step by step. It is written in vanilla HTML, CSS and JavaScript, with no build step and no dependencies.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 section 1, Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [C4 Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) and [arc42 section 11, risks](02-arc42/11-risks-and-technical-debt.md) |
| Running or publishing it | [arc42 section 7, Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. The earlier run did not write them, and this update did not change them.

- [README.md](../README.md): the project overview, the features, how to use the page and the folder structure.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short architecture note for contributors. Its diagram is out of date, see [arc42 section 11](02-arc42/11-risks-and-technical-debt.md), R-08.
- [CLAUDE.md](../CLAUDE.md): working rules for contributors and tools.
- [Instruction.md](../Instruction.md): a setup note that asks for the project docs.
- Per-file notes at the repository root, one for each page and script: `index.html.md`, `style.css.md`, `engine.js.md`, `main.js.md`, `queue.js.md`, `stack.js.md` and `ui.js.md`.

All of these root files are published with the site (inferred). See [arc42 section 11](02-arc42/11-risks-and-technical-debt.md), R-11.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `ee1aaff` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. Code unchanged since `2d808c7` |
