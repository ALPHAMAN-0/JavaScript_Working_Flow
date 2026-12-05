# Architecture (arc42)

The architecture is described here in the arc42 template, one file per section. The app is a small static web page with no server, no build step and no dependencies. It simulates how the JavaScript runtime handles the learner's code, and it shows each step in panels for the call stack, Web APIs, queues and the event loop. The main code is in `js/engine.js` (simulation), `js/ui.js` (rendering) and `js/main.js` (controller). The diagrams are in [C4 model](../03-c4-model/README.md).

| § | Section | Summary |
|---|---------|---------|
| 1 | [01-introduction-and-goals.md](01-introduction-and-goals.md) | What the tool does for a learner, the top quality goals and the stakeholders |
| 2 | [02-architecture-constraints.md](02-architecture-constraints.md) | No build, no network, a fixed script order, and the conventions to keep |
| 3 | [03-context-and-scope.md](03-context-and-scope.md) | One learner, one browser, no external systems. Inputs and outputs |
| 4 | [04-solution-strategy.md](04-solution-strategy.md) | The main choices and how each quality goal is met, each linked to its ADR |
| 5 | [05-building-block-view.md](05-building-block-view.md) | The five scripts, the engine's parts and the controller's parts |
| 6 | [06-runtime-view.md](06-runtime-view.md) | Run, the Promise-before-timer order, and async/await with its gap |
| 7 | [07-deployment-view.md](07-deployment-view.md) | Open `index.html` locally, the GitHub Pages publishing (inferred), no CI |
| 8 | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) | Input, errors, feedback, state, the `innerHTML` risk and rendering |
| 9 | [09-architecture-decisions.md](09-architecture-decisions.md) | Links to every ADR and the sections each one affects |
| 10 | [10-quality-requirements.md](10-quality-requirements.md) | The quality tree and six quality scenarios, two of them not met |
| 11 | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) | Fifteen risks and debt items found in the code, with mitigations |
| 12 | [12-glossary.md](12-glossary.md) | The terms used in the code and the docs |

## Quick tour

For a ten-minute overview, read section 1 (what the tool is), section 3 (the context diagram in C4 Level 1), section 4 (the main choices) and section 5 (the modules).

Related: [ADRs](../04-adr/README.md), [C4 model](../03-c4-model/README.md), [requirements traceability matrix](../05-rtm/README.md) and [Docs as Code](../01-docs-as-code/README.md).

**Evidence:** `README.md`, `js/main.js`, `js/engine.js`, `js/ui.js`, `index.html`
